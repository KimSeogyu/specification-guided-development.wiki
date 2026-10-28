# 생성 API

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs-English)

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

**Alpha.4 추가 기능:** 이 문서는 기존에 고정한 소스 기준을 유지한다. 새 v2 연산 binding, 통제된 계약 비교, MCP 응답 변경과 artifact 준비 경로는 [payload 보존 연산과 계약 비교](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)에서 확인한다.

생성 API는 **현재 상태와 입력에 허용된 전이만 소유자(owner)에 반영하는 인터페이스**다. 상태를 직접 수정하는 대신 생성된 메서드를 호출하면, 소유자가 모델의 guard를 평가하고 상태와 revision을 함께 갱신한다. 현재 구현은 호출 시점에 전이 가능 여부를 검사하는 방식이므로 `send('Submit')`처럼 disabled 상태에서의 호출도 컴파일될 수 있다. 이 경우 실행 결과는 거절이며 기존 상태와 revision은 그대로 유지된다.

## v2 유한 상태

| TypeScript | Rust |
| --- | --- |
| `createApprovalMachine()` | `ApprovalMachine::new()` |
| `isApprovalMachine(value)` | 별도 crate의 구체 owner type |
| `machine.read()` | `machine.read()` |
| `machine.send('Approve')` | `machine.send(Event::Approve)` |

TypeScript의 반환값은 성공 시 `{ok:true,event,before,after}`, 실패 시 `{ok:false,reason,state}`로 구분된다. 실패 이유는 `disabled`, `unknown-event`, `revision-exhausted`이며, Rust에서는 같은 결과를 `Result<Receipt,TransitionError>`로 표현한다. Rust의 `Event::model_name()`과 `Event::from_model_name()`은 생성된 이벤트와 원래 모델 label 사이의 변환을 제공한다.

Snapshot JSON은 `model`, `modelRevision`, `nodeId`, `revision`, tagged `values`를 담는다. revision과 정수 모델 값은 decimal string으로 저장해 JavaScript Number의 정밀도 손실 없이 전달한다. 성공한 self-loop도 하나의 전이 관찰로 기록하므로 revision이 증가하며, u64 최댓값에 도달하면 이후 전이를 거절한다.

TypeScript 소유자는 node와 revision을 closure 안에 보관하고, 외부에 노출하는 facade·메서드·전이 기록(receipt)·snapshot을 동결한다. `is<ClassName>`은 module-local `WeakSet`를 사용해 해당 모듈에서 생성한 소유자인지 확인한다. 다른 경계에서 전달받은 소유자를 사용할 때는 이 인증을 적용해야 하며, 구조가 같은 복사본이나 Proxy는 인증을 통과하지 못한다.

Rust 소유자는 별도 crate의 private field로 상태를 보관하고 snapshot을 독립된 owned copy로 반환한다. raw-state constructor, mutable state reference, `Clone`, `Deserialize`, restore API를 제공하지 않아 호출자가 임의의 상태를 주입하는 경로를 제한한다. 이 계약은 safe Rust 호출자를 전제로 한다. 생성 crate의 `forbid(unsafe_code)` 적용 범위는 해당 crate이므로 consumer crate에도 같은 안전 원칙을 적용해야 한다.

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

Rust에서도 `FactMachine::new()`로 소유자를 만들고 `send("A")`로 입력을 전달한다. action 선택은 생성된 guard가 담당하므로, `send('Same')`은 Same action을 지정하는 대신 `Same`이라는 payload identity를 입력하는 호출이다.

입력의 표현은 변경할 수 없는 Unicode 문자열 identity다. 소유자는 모델의 scalar 문자열 `"none"`과 data atom `none`을 각각 `kind:"string"`, `kind:"data"`로 구분하고 data에는 domain tag를 붙인다. 이렇게 고정된 identity의 비교 의미를 사용하며, 사용자 객체의 equality를 callback으로 넘기는 형태는 지원하지 않는다.

성공한 전이 기록은 `action`, `before`, `after`, `updates`를 포함한다. 이 중 `updates`는 각 값이 literal, 입력, 이전 상태 변수 중 어디에서 왔는지 기록하므로 애플리케이션에서 완전한 값을 연결할 때 활용할 수 있다. Symbolic snapshot은 `nodeId` 없이 모델의 값들을 표현하며, 반환 형식은 TypeScript의 `ok` union과 Rust의 `Result`를 따른다.

## v4 payload와 provenance 분리

```ts
import { createFactEnvelopeMachine } from './dist/machine.js';
const facts = createFactEnvelopeMachine();
facts.send('A', 'r1'); // Insert
facts.send('B', 'r2'); // Clash
facts.send('B', 'r3'); // Clash, latest rejected provenance 갱신
facts.send('A', 'r4'); // Same, 기존 complete state 유지
```

위 실행이 끝나면 stored에는 A/r1, rejected에는 B/r3이 남는다. Rust도 `send("A", "r1")`처럼 같은 순서의 primitive argument를 사용한다. 인자 순서는 symbolic IR의 `inputs`에 정의되며 개수는 2–3개로 고정된다. TypeScript는 실행 시에도 인자 수와 primitive 형식을 확인하고, 서로 다른 domain에 전달된 같은 문자열은 별개의 atom으로 유지한다.

## 준비와 commit

v3/v4 소유자는 `read`, `prepare`, `send`를 제공한다. `prepare`로 제안된 전이를 먼저 살펴본 뒤 commit할 수 있으며, `send`는 이 준비와 commit을 한 번에 수행하는 경로다.

```ts
const prepared = facts.prepare('B', 'r5');
if (prepared.ok) {
  // prepared.receipt는 제안된 결과다. 아직 owner는 변하지 않았다.
  const result = prepared.commit();
  // 이 commit closure는 원래 owner/revision에 묶여 있다.
}
```

TypeScript의 준비 객체는 원래 소유자와 revision에 묶인 commit closure를 가진다. 준비 객체를 버리면 상태는 유지되고, 이미 소비한 객체는 `consumed-preparation`, 소유자가 전진한 뒤의 오래된 객체는 `stale-preparation`으로 거절된다. 그 밖의 실패 이유는 `invalid-input`, `disabled`, `ambiguous`, `revision-exhausted`다. 공개된 receipt는 제안된 전이를 읽는 데이터이며, 실제 commit은 준비 객체의 closure를 통해 수행한다.

Rust의 `prepare(&mut self, ...)`는 소유자를 빌린 `PreparedTransition<'_>`을 반환한다. 호출자는 `receipt()`로 제안된 결과를 확인한 뒤 `commit(self)`로 준비 객체를 소비하며, borrow가 유지되는 동안 소유자에 대한 충돌하는 접근은 Rust가 제한한다. Commit은 application callback 없이 소유자 내부 상태를 갱신한다. 외부 effect와의 원자적 결합은 별도의 통합 계약에서 다룬다.

근거: [symbolic TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-typescript.ts), [symbolic Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/symbolic-rust.ts), [prepared-owner 회귀 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/prepared-owners.test.ts), [product 입력 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/product-input-backends.test.ts).

## v1 선언·의존성 checker

```ts
transition("Open", "Submit", "Submitted");
```

v1 checker는 위 선언의 source/action/target triple이 graph에 있는지 검사하는 소스 진단 도구다. 런타임 상태와 handler 효과를 연결하는 역할은 애플리케이션에 남는다. Rust transition-only checker는 동일한 세 literal을 가진 함수 호출과 macro를 모두 받는다. 같은 파일에 dependency checker도 적용한다면, 해당 profile의 opaque macro 제한에 맞춰 함수 호출을 사용한다.

```sh
node OUT/typescript/checker.mjs --root /absolute/app src/orders.ts
cargo run --manifest-path OUT/rust/Cargo.toml -- \
  --root /absolute/app src/orders.rs
```

Checker는 명시적으로 전달받은 파일에서 지원 syntax를 검사한다. TypeScript의 내부 import는 native TS module resolution으로 해석하며, external package와 unresolved bare package는 내부 의존성 검사 범위에서 제외한다. Rust는 지원하는 `use`/`mod` 구문을 분석하므로 로컬 의존성에는 `crate`, `self`, `super` qualification을 사용한다. 이 분석은 전체 Rust name resolution이나 런타임 호출 순서가 아니라 선언된 의존성 경계를 대상으로 한다.

다음: [행과 파티션 소유권](Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership), [보장과 한계](Roadmap%E2%80%90and%E2%80%90Guarantees).

근거: [v1 compiler contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/compiler.md), [TS checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/typescript.ts), [Rust checker generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/rust.ts).
