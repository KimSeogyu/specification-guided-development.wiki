# 빠른 시작

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart-English)

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

Approval 예제는 승인 후에만 제출할 수 있는 흐름을 모델링한다. v2 full-state 소유자가 `phase`와 `approved`를 함께 보관하므로, 같은 `phase="New"`에서도 승인 여부에 따라 `Submit`을 허용하거나 거절한다.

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

`fetch-tlc.mjs`는 고정된 JAR을 내려받아 무결성을 확인한다. 컴파일러는 준비된 JAR을 입력으로 받으므로, 기존 파일을 사용할 때도 controlled profile의 pin과 일치하는 파일을 지정한다.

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

`.runtime/approval/view/index.html`을 열면 두 변수를 포함한 concrete state를 볼 수 있다. 최초 생성에는 비어 있는 output directory를 사용하고, 애플리케이션 소스는 별도 경로에 둔다.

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

첫 `Submit`은 기존 상태를 유지한 채 거절되고, `Approve` 후의 `Submit`은 성공한다. `approved`는 owner 내부의 전이로 변경하며, `read()`가 반환하는 snapshot은 독립적인 복사본이다.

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

`--check`는 현재 입력을 다시 검증하고 생성한 결과를 기존 owned output과 비교하는 읽기 전용 검사다. 요구사항이 바뀌면 모델과 불변식을 먼저 수정한 뒤 차이를 검토한다. 검토한 변경은 `--check` 없이 재생성하여 반영한다. 이렇게 모델을 원본으로 유지하면 다음 생성에서도 같은 정책을 재현할 수 있다.

다음 단계: [생성 API](Generated%E2%80%90APIs), [프로젝트 스키마](Project%E2%80%90Schema), [검증과 개발](Verification%E2%80%90and%E2%80%90Development).

근거: [Approval project](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/approval/project.json), [finite guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [TS generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-typescript.ts), [Rust generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/owned-rust.ts), [TLC helper](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/scripts/fetch-tlc.mjs).
