# 검증과 개발

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English)

**alpha.3 호환성:** 현재 릴리즈는 `sgd-build-summary-v2`와 `projected-tlc`를 사용하고, `src/resource-protocol.ts`와 전용 검증기 테스트를 제거했다. 아래 예제는 과거 소스 기준을 유지한다. [alpha.3 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903)를 확인하고 이전 API나 요약 형식을 현재 계약으로 사용하지 않는다.

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

**Alpha.4 추가 기능:** 이 문서는 기존에 고정한 소스 기준을 유지한다. 새 v2 연산 binding, 통제된 계약 비교, MCP 응답 변경과 artifact 준비 경로는 [payload 보존 연산과 계약 비교](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)에서 확인한다.

## 모델 변경부터 애플리케이션 검증까지

개발 흐름은 요구사항을 모델로 정리하고, 생성된 계약을 실제 상태 소유자에 연결한 뒤 native 동작을 확인하는 순서로 진행한다. 새 기능과 요구 변경에도 같은 절차를 적용한다.

1. **보호할 경계를 정한다.** 상태, 실제 owner, 입력 provenance, 허용 effect, 제외할 code path를 기록한다.
2. **성공·실패 사례를 모델링한다.** Phase가 같아도 guard가 다르면 별도 상태로 표현한다. 잘못된 구현을 드러내는 invariant를 작성한다.
3. **지원 profile을 선택한다.** 선언·import 검사에는 v1을, 런타임 상태 보호에는 해당 실행 프로필을 사용한다.
4. **TLC와 생성을 실행한다.** Symbolic profile은 orbit와 original-action oracle을 포함하는 `build`를 사용한다.
5. **생성 API를 실제 owner에 연결한다.** 별도의 handwritten state, caller-selected action, 우회 constructor와 writer 경로를 함께 검토한다.
6. **거절 사례를 실행한다.** Disabled transition, forged row, stale preparation, wrong group에서 기존 상태가 유지되는지 확인한다.
7. **Native 동작과 freshness를 확인한다.** Build와 tests로 handler·외부 IO를 검사하고, freshness로 생성물의 일치 여부를 확인한다.
8. **변경한 원본에서 재생성한다.** 모델이나 binding을 수정한 뒤 생성과 검증을 반복한다.

실패가 구현 오류인지, 모델 누락인지, 진짜 요구 변경인지 구분한 뒤 해당 원본을 고친다. 관찰된 수정·수동 개입·비용도 유지보수 증거로 기록한다.

## 로컬 기본 검증

```sh
npm ci
node scripts/fetch-tlc.mjs
export TLA2TOOLS_JAR="$PWD/.runtime/tla2tools.jar"
npm run check
npm run build
```

`npm run check`는 TypeScript typecheck, Node test suite, Rust binding tests, Codex-host **protocol test**를 실행한다. Protocol test는 host 통신을 다루는 test script이며, 설치된 agent의 전체 개발 흐름은 아래의 별도 host 절차로 확인한다.

TLC integration을 포함하려면 `TLA2TOOLS_JAR`를 설정한다. 실행 결과에서는 pass·fail·skip을 구분하고, 사용한 commit과 JAR을 함께 기록한다. 아래 테스트 지도는 각 기능의 재현 위치를 찾는 기준으로 사용한다.

## 테스트 지도

| 영역 | 대표 파일과 검사 내용 |
| --- | --- |
| v1 진단 | `typescript.test.ts`, `rust.test.ts`, `compiler.test.ts`: 허용·금지·unsupported syntax, source span |
| full finite | `finite-*.test.ts`, `owned-*.test.ts`: full valuation, controlled inputs, native privacy, complete state/action decision |
| symbolic | `symbolic-*.test.ts`: semantic UID, original-action oracle, guards, stutter, ambiguity, regeneration |
| independent input | `product-*.test.ts`: domain 분리, tuple, complete provenance, native parity |
| preparation/row | `prepared-owners.test.ts`, `row-*.test.ts`: stale/reuse, exact row copy, source Eq, forged DTO |
| partition | `partition-*.test.ts`: controller law, grouping, duplicate baseline, 모든 conflict/count, single consume |
| resource/codec | `resource-*.test.ts`, `protocol-input-profile.test.ts`, `codec-recipe.test.ts`: abstract relation·실패 관찰·constructor/source closure |
| 출력·UI | `output-check.test.ts`, `output-recovery.test.ts`, `visualize*.test.ts`: 차이 진단, 종료 복구, graph/zoom |
| plugin | `plugins.test.ts`, packaging/native-delivery tests와 `scripts/verify-plugins.mjs`: 독립 runtime·MCP·native artifacts |

Native source analyzer의 추가 mutation tests는 `tools/rust-bindings/tests/`에 있다. 각 테스트의 변형 입력과 기대 진단을 보면 어떤 위반을 탐지하는지 확인할 수 있다.

## 확장 재현 명령

```sh
npm run demo
npm run verify:ingestion
npm run verify:partition
npm run plugins:package
npm run plugins:verify
```

- `demo`: 실제 TLC, v1 TS/Rust positive·negative example, combined graph
- `verify:ingestion`: 같은 application source에 architecture/behavior binding과 native tests 적용
- `verify:partition`: finite controller와 의도한 invariant/action-property 반례 확인
- plugin package/verify: 독립 package runtime과 복사된 cache의 workflow 확인

Copied-cache 검사는 package의 독립 실행을 확인한다. 설치된 host의 discovery, login, tool permission과 전체 개발 흐름은 별도로 검증한다. 절차와 관찰 결과는 [native plugin guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/plugins.md), [host verification](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codex-host-verification.md), [native pilot 기록](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md)에서 확인한다.

## CI 구성

고정 SHA의 `ci` workflow는 Ubuntu에서 Node 24, Java 17, stable Rust를 준비하고 locked npm install, TLC fetch, `npm run check`, build, ingestion, partition, plugin package/verify를 실행한다.

별도의 `native-rust` workflow는 Ubuntu와 Windows에서 helper `fmt`, locked tests, actual Funding codec native fixture, all-target Clippy를 실행한다. PR 검토 시에는 해당 head SHA의 실행 결과를 이 구성과 함께 확인한다.

## 플러그인 배포 모델

Codex와 Claude Code package는 별개의 manifest·skill·MCP 설정과 runtime을 가진다. package 과정은 CLI와 production dependencies 및 host-specific native helper를 넣는다. 설치 package에는 독립 실행에 필요한 runtime이 포함된다. Launcher는 host의 platform/architecture와 runtime의 일치 여부를 확인한다.

`node plugins/package.mjs`로 package를 준비하고, `--archive-out`으로 archive를 만든다. 사용자 설정을 바꾸는 설치는 package 준비 이후의 별도 단계다. 공개 alpha archive는 macOS arm64용이므로 다른 platform은 실행할 host에서 준비한다. 사용할 archive의 release와 source revision도 함께 확인한다.

근거: [repository 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/AGENTS.md), [개발 방법](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [package scripts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/package.json), [CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/ci.yml), [native CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/rust-source.yml), [검증 이력](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md), [plugin packaging](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/plugins/package.mjs).
