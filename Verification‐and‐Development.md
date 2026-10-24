# 검증과 개발

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development-English)

## 변경의 기본 순서

1. **경계를 먼저 쓴다.** 보호할 상태, 실제 owner, 입력 provenance, 허용 effect, 제외하는 code path를 정한다.
2. **성공·실패 사례를 모델링한다.** 같은 phase라도 guard가 다른 상태를 합치지 않는다. 잘못된 구현에서 실제로 실패할 invariant를 만든다.
3. **지원 profile을 고른다.** 미지원 source를 부분 성공으로 취급하거나 v1 projection을 runtime authority처럼 쓰지 않는다.
4. **TLC와 생성 검증을 실행한다.** symbolic이라면 orbit와 original-action oracle까지 완료한 `build`가 필요하다.
5. **생성 API를 실제 권한 경계에 연결한다.** 병렬 handwritten state, caller-selected action, 우회 constructor/writer가 남는지 확인한다.
6. **forbidden 사례를 먼저 확인한다.** disabled transition, forged row, stale preparation, wrong group 등이 state를 바꾸지 않아야 한다.
7. **native build/test와 freshness를 함께 실행한다.** 모델·생성 코드가 맞아도 handler와 외부 IO는 별도로 검사한다.
8. **요구 변경은 같은 루프를 반복한다.** generated policy 수정을 예외 처리로 쓰지 않는다.

실패가 구현 오류인지, 모델 누락인지, 진짜 요구 변경인지 구분한 뒤 해당 원본을 고친다. 관찰된 수정·수동 개입·비용도 유지보수 증거로 기록한다.

## 로컬 기본 검증

```sh
npm ci
node scripts/fetch-tlc.mjs
export TLA2TOOLS_JAR="$PWD/.runtime/tla2tools.jar"
npm run check
npm run build
```

`npm run check`는 TypeScript typecheck, Node test suite, Rust binding tests, Codex-host **protocol test**를 실행한다. 마지막 항목은 test script이며 실제 로그인된 Codex CLI host trial과 다르다. 이 Wiki 작성 과정에서는 사용자 컴퓨터나 실제 agent CLI를 실행하지 않았다.

TLC를 조건부로 실행하는 integration tests는 `TLA2TOOLS_JAR`가 없으면 skip될 수 있다. skip을 모델 검사 성공으로 보고하지 않는다. 본 Wiki의 test 목록은 고정 source에서 확인한 재현 절차·coverage이며, 이번 문서 작업에서 전체 suite를 새로 실행했다는 결과가 아니다.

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

Native source analyzer의 추가 mutation tests는 `tools/rust-bindings/tests/`에 있다. Test 개수보다 실제 반례가 무엇을 거절하는지와 scope가 중요하다.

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

Copied-cache 성공은 실제 설치된 host의 discovery·login·tool permission·전체 개발 loop 성공과 다르다. 별도 실제 host 절차는 [native plugin guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/plugins.md), [host verification](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codex-host-verification.md), [native pilot 기록](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md)을 읽고 수행한다.

## CI에 실제로 있는 검사

고정 SHA의 `ci` workflow는 Ubuntu에서 Node 24, Java 17, stable Rust를 준비하고 locked npm install, TLC fetch, `npm run check`, build, ingestion, partition, plugin package/verify를 실행한다.

별도의 `native-rust` workflow는 Ubuntu와 Windows에서 helper `fmt`, locked tests, actual Funding codec native fixture, all-target Clippy를 실행한다. Workflow 정의가 있다고 현재 commit의 모든 원격 실행이 성공했다는 뜻은 아니다. PR에서는 정확한 head SHA의 check 결과를 별도로 확인한다.

## 플러그인 배포 모델

Codex와 Claude Code package는 별개의 manifest·skill·MCP 설정과 runtime을 가진다. package 과정은 CLI와 production dependencies 및 host-specific native helper를 넣는다. 설치 package는 옆 source checkout에 의존하지 않으며 runtime platform/architecture가 다르면 launcher가 거절한다.

Source preparation은 `node plugins/package.mjs`, archive는 `--archive-out`으로 수행한다. Package 준비만으로 사용자 global agent 설정을 변경하거나 설치하지 않는다. 공개 alpha archive는 macOS arm64 기준이며 다른 platform은 해당 host에서 준비해야 한다. 공개 archive와 최신 source의 차이를 먼저 확인한다.

근거: [repository 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/AGENTS.md), [개발 방법](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [package scripts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/package.json), [CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/ci.yml), [native CI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/.github/workflows/rust-source.yml), [검증 이력](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md), [plugin packaging](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/plugins/package.mjs).
