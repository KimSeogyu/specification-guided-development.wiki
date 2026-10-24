# 생성 API

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English)

생성 API의 핵심은 **허용되지 않은 상태를 owner 안에 commit할 공개 경로를 주지 않는 것**이다. 모든 disabled 호출을 타입 수준에서 표현 불가능하게 만드는 per-state typestate는 아니다. 예를 들어 `send('Submit')` 자체는 컴파일될 수 있지만 현재 상태에서 disabled라면 거절되고 state와 revision이 유지된다.

## v2 유한 상태

| TypeScript | Rust |
| --- | --- |
| `createApprovalMachine()` | `ApprovalMachine::new()` |
| `isApprovalMachine(value)` | 별도 crate의 구체 owner type |
| `machine.read()` | `machine.read()` |
| `machine.send('Approve')` | `machine.send(Event::Approve)` |

TypeScript 성공은 `{ok:true,event,before,after}`, 실패는 `{ok:false,reason,state}`다. reason은 `disabled`, `unknown-event`, `revision-exhausted`다. Rust는 `Result<Receipt,TransitionError>`를 돌려준다. `Event::model_name()`과 `Event::from_model_name()`이 원래 모델 label을 대응시킨다.

Snapshot JSON에는 `model`, `modelRevision`, `nodeId`, decimal-string `revision`, tagged `values`가 있다. 정수 모델 값도 decimal string으로 보존하여 JavaScript Number의 정밀도에 의존하지 않는다. 성공한 self-loop도 revision을 증가시키며 u64 최댓값에서는 거절한다.

TypeScript owner의 node/revision은 closure에 있고 facade, 메서드, receipt, snapshot은 frozen이다. `is<ClassName>`은 module-local `WeakSet`로 인증하므로 구조적으로 같은 객체나 Proxy가 원래 owner가 되지는 않는다. 다른 곳에서 owner를 전달받는 경계는 이 인증을 실제로 사용해야 한다.

Rust owner의 field는 private이며 raw-state constructor, mutable state reference, `Clone`, `Deserialize`, restore API가 없다. Snapshot은 owned copy다. 생성 crate의 `forbid(unsafe_code)`가 다른 consumer crate의 unsafe까지 금지하는 것은 아니므로 safe Rust caller가 계약의 전제다.

근거: [TS finite generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-typescript.ts), [Rust finite generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-rust.ts), [TS 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/owned-typescript.test.ts), [Rust 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/owned-rust.test.ts).

## v3 실제 입력으로 action 선택

[Fact 예제](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-merge/project.json)를 build한 TypeScript package에서는 다음 순서로 사용한다.

```ts
import { createFactMachine } from './dist/machine.js';
const facts = createFactMachine();
facts.send('A'); // Insert: stored A
facts.send('B'); // Clash: stored A, rejected B
facts.send('C'); // Clash: stored A, rejected C
facts.send('A'); // Same: 전체 모델 값 유지
const snapshot = facts.read();
```

Rust도 `FactMachine::new()`와 `send("A")`를 쓴다. 호출자는 action 이름을 고르지 않는다. `send('Same')`은 `Same`이라는 payload identity를 전달하는 것이며 action 선택은 생성된 guard가 수행한다.

입력은 immutable Unicode string identity다. 모델의 scalar 문자열 `"none"`과 data atom `none`은 각각 `kind:"string"`, `kind:"data"`로 구분한다. data에는 domain tag도 있다. 이는 사용자 객체에 대한 임의 Eq callback이 아니다.

성공 receipt는 `action`, `before`, `after`, `updates`를 보존한다. `updates`는 literal/input/old-state variable이라는 assignment origin을 담는다. Symbolic snapshot에는 `nodeId`가 없다. TypeScript는 `ok` union, Rust는 `Result`를 쓴다.

## v4 payload와 provenance 분리

```ts
import { createFactEnvelopeMachine } from './dist/machine.js';
const facts = createFactEnvelopeMachine();
facts.send('A', 'r1'); // Insert
facts.send('B', 'r2'); // Clash
facts.send('B', 'r3'); // Clash, latest rejected provenance 갱신
facts.send('A', 'r4'); // Same, 기존 complete state 유지
```

최종 모델은 stored A/r1, rejected B/r3을 유지한다. Rust도 `send("A", "r1")`처럼 같은 순서의 primitive argument를 쓴다. 순서는 symbolic IR의 `inputs`에서 정하며 2–3개로 고정한다. TypeScript는 인자 수와 primitive 형식을 런타임에도 확인한다. 서로 다른 domain에 같은 문자열을 넣어도 같은 atom으로 합치지 않는다.

## 준비와 commit

v3/v4 generated owner에는 `read`, `prepare`, `send`가 있다. `send`는 private preparation과 commit을 한 번에 수행하는 편의 경로다.

```ts
const prepared = facts.prepare('B', 'r5');
if (prepared.ok) {
  // prepared.receipt는 제안된 결과다. 아직 owner는 변하지 않았다.
  const result = prepared.commit();
  // 이 commit closure는 원래 owner/revision에 묶여 있다.
}
```

TypeScript preparation을 버리면 상태가 바뀌지 않는다. 이미 소비한 것은 `consumed-preparation`, owner가 전진한 뒤 오래된 것은 `stale-preparation`으로 거절한다. 그 밖에 `invalid-input`, `disabled`, `ambiguous`, `revision-exhausted`가 있다. Public receipt 자체가 commit token은 아니다.

Rust의 `prepare(&mut self, ...)`는 owner를 빌린 `PreparedTransition<'_>`을 반환한다. `receipt()`로 제안된 receipt를 읽고 `commit(self)`로 소비한다. borrow가 유지되는 동안 owner에 대한 충돌하는 접근은 Rust가 제약한다. 준비는 외부 effect의 atomicity를 만들어 주지 않으며 commit은 application callback을 받지 않는다.

근거: [symbolic TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-typescript.ts), [symbolic Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-rust.ts), [prepared-owner 회귀 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/prepared-owners.test.ts), [product 입력 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/product-input-backends.test.ts).

## v1 checker는 다른 종류의 API

```ts
transition("Open", "Submit", "Submitted");
```

이 선언은 graph에 triple이 있는지 검사한다. v2 이상의 owner API가 아니며 handler 효과나 실제 runtime state를 연결해 주지 않는다. Rust transition-only checker는 함수 호출과 동일한 세 literal의 macro 형식을 받지만, dependency checker와 같은 파일에 적용하려면 opaque macro 제한 때문에 함수 호출을 사용한다.

```sh
node OUT/typescript/checker.mjs --root /absolute/app src/orders.ts
cargo run --manifest-path OUT/rust/Cargo.toml -- \
  --root /absolute/app src/orders.rs
```

검사 대상은 명시적으로 전달한 파일과 지원 syntax다. TypeScript internal import는 native TS module resolution을 쓰지만 external package와 unresolved bare package는 내부 boundary 밖이다. Rust는 supported `use`/`mod`를 분석하며 전체 Rust name resolution은 아니다. 로컬 dependency는 `crate`, `self`, `super` qualification을 사용한다. import 규칙은 runtime call order를 증명하지 않는다.

다음: [행과 파티션 소유권](Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership), [보장과 한계](Roadmap%E2%80%90and%E2%80%90Guarantees).

근거: [v1 compiler contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/compiler.md), [TS checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/typescript.ts), [Rust checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/rust.ts).
