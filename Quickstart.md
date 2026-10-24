# 빠른 시작

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart-English)

이 예제는 같은 `phase="New"`에서도 `approved` 값에 따라 `Submit` 가능 여부가 달라지는 모델이다. v1 투영이 아니라 v2 full-state 소유자를 사용한다.

## 준비

소스 checkout의 요구사항은 Node.js 22 이상이다. 실제 TLC에는 Java와 고정된 `tla2tools.jar`, Rust 예제에는 Cargo가 필요하다. CI는 Node 24와 Java 17을 사용한다. TypeScript는 **정확히 7.0.2**이며 unstable native API도 이 버전에 맞춘다.

```sh
git clone https://github.com/KimSeogyu/specification-guided-development.git
cd specification-guided-development
git checkout 67514ec9be6ac1279f6060c5c33dc74f54557923
npm ci
node scripts/fetch-tlc.mjs
export TLA2TOOLS_JAR="$PWD/.runtime/tla2tools.jar"
npm run build
```

`fetch-tlc.mjs`는 명시적으로 고정 JAR을 내려받고 무결성을 확인하는 helper다. 컴파일러 자체는 JAR을 자동 다운로드하지 않는다. 사용자가 이미 가진 JAR을 쓰더라도 controlled profile의 정확한 pin과 일치해야 한다.

## 모델과 프로젝트

[실제 모델](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/Approval.tla)은 `Init`에서 `phase="New", approved=FALSE`로 시작한다. `Approve`는 Boolean을 바꾸고, `Submit`은 `approved=TRUE`일 때만 `Submitted`로 이동한다. `Wait`는 terminal self-loop다. [설정](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/Approval.cfg)은 `TypeOK`와 `ApprovedBeforeSubmission`을 검사한다.

```json
{
  "version": 2,
  "profile": "finite-owned",
  "name": "Approval",
  "spec": "Approval.tla",
  "config": "Approval.cfg",
  "targets": ["typescript", "rust"],
  "binding": { "className": "ApprovalMachine" }
}
```

```sh
node dist/cli.js build --project examples/approval/project.json \
  --jar "$TLA2TOOLS_JAR" --out .runtime/approval
node dist/cli.js inspect --ir .runtime/approval/automaton.json
node dist/cli.js visualize --ir .runtime/approval/automaton.json \
  --out .runtime/approval/view
```

`.runtime/approval/view/index.html`을 열면 전체 concrete state를 볼 수 있다. 최초 output은 비어 있어야 한다. 애플리케이션 소스를 이 output에 넣지 않는다.

## TypeScript 실행

```sh
npm install --prefix .runtime/approval/typescript
npm run build --prefix .runtime/approval/typescript
node --input-type=module <<'JS'
import { createApprovalMachine } from './.runtime/approval/typescript/dist/machine.js';
const machine = createApprovalMachine();
console.log(machine.send('Submit'));  // disabled, 상태와 revision 유지
console.log(machine.send('Approve')); // 성공
console.log(machine.send('Submit'));  // 성공
console.log(machine.send('Wait'));    // self-loop도 성공, revision 증가
console.log(machine.read());
JS
```

호출자가 `approved=true`를 직접 쓰는 API는 없다. Snapshot을 수정해도 owner의 state를 바꿀 수 없다.

## Rust 연결

생성된 `.runtime/approval/rust/README.md`의 실제 package name과 path dependency alias를 적용한 별도 consumer에서 다음 코드를 사용한다. 아래 코드는 `authority` alias를 설정한 consumer의 본문이다.

```rust
#![forbid(unsafe_code)]
use authority::{ApprovalMachine, Event};

fn main() {
    let mut machine = ApprovalMachine::new();
    assert!(machine.send(Event::Submit).is_err());
    machine.send(Event::Approve).unwrap();
    machine.send(Event::Submit).unwrap();
    let snapshot = machine.read();
    println!("{snapshot:?}");
}
```

Rust owner crate 자체의 확인은 다음 명령으로 할 수 있다. consumer build/test는 별도로 실행한다.

```sh
cargo check --manifest-path .runtime/approval/rust/Cargo.toml
```

## 변경 확인

```sh
node dist/cli.js build --project examples/approval/project.json \
  --jar "$TLA2TOOLS_JAR" --out .runtime/approval --check
```

`--check`는 현재 입력으로 다시 검증·생성한 결과와 owned output을 비교하며 managed file을 갱신하지 않는다. 요구사항이 바뀌면 모델·불변식을 먼저 바꾸고, 차이를 검토한 뒤 `--check` 없이 명시적으로 재생성한다. 생성 코드를 직접 수정해 통과시키지 않는다.

다음 단계: [생성 API](Generated%E2%80%90APIs), [프로젝트 스키마](Project%E2%80%90Schema), [검증과 개발](Verification%E2%80%90and%E2%80%90Development).

근거: [Approval project](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/project.json), [finite guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-typescript.ts), [Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-rust.ts), [TLC helper](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/scripts/fetch-tlc.mjs).
