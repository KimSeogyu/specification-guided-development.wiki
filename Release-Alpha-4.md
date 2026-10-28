# Alpha.4: payload를 보존하는 연산과 계약 비교

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4-English)

**alpha.3 호환성:** 현재 릴리즈는 `sgd-build-summary-v2`와 `projected-tlc`를 사용하고, `src/resource-protocol.ts`와 전용 검증기 테스트를 제거했다. 아래 예제는 과거 소스 기준을 유지한다. [alpha.3 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903)를 확인하고 이전 API나 요약 형식을 현재 계약으로 사용하지 않는다.

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

2026-10-25에 공개된 [0.2.0-alpha.4](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.4)는 동기 연산의 성공·실패·거부 후에도 실제 payload를 보존하는 경계를 생성한다. 구조적 계약 비교와 간결한 MCP 응답도 추가되었다. 이 문서는 릴리즈 커밋 `2fc9b5247e003425bd7a161af8210e35d2643bfe`를 기준으로 하며, 이전 소스에 고정된 프로필 가이드를 보완한다.

## 연산 중에도 실제 payload의 소유권 유지

애플리케이션이 이미 소비한 보고서는 상태 receipt만으로 보존할 수 없다. retained-operation 프로필은 유한 상태 소유자와 실제 payload를 하나의 생성된 private 경계 안에 둔다. 동기 callback은 payload를 빌려 사용한다. 호출자가 성공을 따로 선언하는 대신, callback이 실제로 반환한 결과에 따라 모델 action을 선택한다.

v2 `finite-owned` 프로젝트에서 이 옵션을 사용한다. binding에는 `operation.kind: "retained-operation"`, 서로 다른 `start`·`success`·`failure` action, Boolean `retainedVariable`을 지정한다. 컴파일러가 유한 그래프와 연산 계약을 검사한 뒤 TypeScript 또는 Rust를 생성한다. 릴리즈에는 수정해서 사용할 수 있는 [ReportCustody 모델](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/examples/retained-operation/ReportCustody.tla)과 [프로젝트 설정](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/examples/retained-operation/project.json)이 포함된다.

Rust의 `finalize(payload, writer)`는 `FnOnce(&T) -> Result<R, E>` 형태로 payload를 빌려준다. private 결과의 `payload()`, `status()`, `snapshot()`으로 내용을 살펴보고, `into_parts()`로 소유권을 명시적으로 넘긴다. TypeScript callback은 동기적으로 `{ ok: true, value }` 또는 `{ ok: false, error }`를 반환한다. 예외나 잘못된 결과도 payload 참조를 보존하면서 실패 action으로 처리한다. 비동기 callback은 지원하지 않는다. Promise 결과를 거부해도 callback이 이미 시작한 작업은 취소되지 않는다.

소유자는 일반적인 반환 경로에서 payload를 유지한다. 모델이 시작을 거부하면 callback을 실행하지 않고 payload를 보존한다. 이 구조는 생성 경계 안에서 시도 전에 값을 소비하는 공개 경로를 없앤다. 재시도 정책은 이미 발생했을 수 있는 외부 효과를 고려한 애플리케이션 계약으로 정한다. 통합할 때도 경계를 private으로 유지해 호출자가 권한을 새로 만들거나 우회하지 못하도록 한다.

릴리즈 노트는 이 구조를 [Parangsae PR #37](https://github.com/KimSeogyu/parangsae/pull/37)의 실제 결과 보존 경계에 연결한다. 이 링크는 애플리케이션 통합 사례이며, Parangsae 자체 릴리즈나 저장 내구성 전체의 증명과는 구분한다.

## 주어진 baseline과 선언된 계약 비교

CLI 명령은 `check-contracts`, MCP 도구는 `sgd_check_contracts`다. `project`, `baseline`, `jar`, 별도 evidence 디렉터리인 `out`에 절대 경로를 준다. candidate와 baseline은 contract-system 프로젝트이며, 지원하는 v3/v4 모델을 통제된 소스·TLC 경로로 수집한다.

비교 대상은 필수 symbolic property, 주어진 baseline의 동작, 선언된 composition이다. 모두 허용된 문법 안에서 검사한다. 지원 범위 밖의 필수 native obligation은 빠뜨리지 않고 실패로 처리한다. 성공 결과에는 범위가 명시된 summary와 관리되는 evidence가 남는다. 소비자는 단순한 통과 여부 대신 실제로 비교한 내용을 확인할 수 있다.

일반 모드는 evidence를 기록한다. `check: true`는 관리 파일을 덮어쓰지 않고 stable artifact와 inventory를 비교하며, log 경로는 기존 출력에 남은 기록을 가리킨다. 의미 있는 baseline을 선택할 책임은 호출자에게 있다. 결과의 `independentlySelectedBaseline`과 `preservationGate`는 미확립 상태로 남으며, native 애플리케이션 전체의 권한도 별도 통합 대상이다.

스키마, 명령 예제, projection 규칙과 지원 composition은 [구조적 계약 가이드](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/structural-contracts.md)에서 확인한다.

## MCP 소비 코드 갱신

`sgd_model`과 `sgd_build`의 기본값은 `detail: "summary"`다. `sgd-build-summary-v1` 응답에는 그래프 범위, 완료된 검사, 출력 경로, evidence의 최신성, 통합 한계가 담긴다. 이전처럼 전체 automaton을 사용하려면 `detail: "full"`을 요청하거나 생성된 IR에 `sgd_inspect`를 호출한다. CLI와 SDK에서는 기존 IR 결과를 계속 사용할 수 있다.

check 모드의 `retained-output` evidence는 이전에 기록된 log를 뜻한다. 이번 호출의 새 log가 저장되었다고 해석하지 않는다. 숫자나 경로를 acceptance evidence로 사용하기 전에 결과에 적힌 검증 범위를 확인한다.

## 실패 진단과 생성물 준비

통제된 TLC 실패에는 `sgd-tlc-failure-v1` 진단이 붙는다. 지원하는 분류는 invariant 위반, action-property 위반, 구문·의미 분석 오류, runner가 관리한 timeout이다. 불완전하거나 인식하지 못한 증거는 `unknown`으로 남긴다. 진단에는 분류된 원인과 다음 조치가 포함되며 `counterexample.status`는 `not-retained`다.

기존 raw 오류 prefix를 파싱하던 코드는 typed diagnostic 필드로 옮긴다. 실패를 고칠 때는 합의한 요구사항을 기준으로 구조적 원인을 수정한다. 검사를 통과시키려고 필수 property를 약화하지 않는다.

컴파일러가 소유하는 Rust 출력은 이제 freshness 비교와 기록 전에 하나의 artifact-preparation 경로와 고정 formatter profile을 거친다. 비교할 bytes와 실제로 기록할 bytes를 맞추는 구조다. 수집한 소스·DOT·XML·log bytes는 포맷 과정에서도 그대로 보존한다. 기록된 rustfmt 버전은 참고 정보이며, 선택한 style 설정과 생성 artifact는 검사 대상에 남는다.

## 패키지 배포와 확인 범위

Alpha.4는 macOS arm64용 Codex TAR.GZ, Claude Code TAR.GZ·ZIP, `release-manifest.json`을 공개한다. marketplace preparer는 ctime만 달라진 경우에는 거부하지 않으며, 수집한 내용·identity·권한·inventory는 계속 검사한다. 이 관찰은 일반적인 소스 변경을 감지하지만 파일시스템의 원자적 snapshot을 만들지는 않는다.

이 릴리즈 커밋의 Claude alpha feed는 여전히 **alpha.3 ZIP**을 가리킨다. 새 릴리즈를 공개하는 것만으로 feed, 설치된 플러그인, 애플리케이션 SDK pin, 실행 중인 세션이 바뀌지 않는다. 대상 archive와 해당 manifest를 명시적으로 선택한다. 배포 경계는 [네이티브 플러그인](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins)에 정리했다.

이번 Wiki 갱신에서는 공개 릴리즈, tag가 가리키는 커밋, 소스 변경, 스키마와 구현을 읽었다. 문서 작업 중 패키지를 설치하거나 런타임 테스트를 실행하지 않았다. 릴리즈 작성자가 기록한 복사 런타임·독립 압축 해제 archive 검사는 이번 소스 확인과 구분한다.

## 한계와 그림

retained 경계가 보장하는 범위는 한 번의 동기 callback과 일반적인 반환 경로다. crash 내구성, payload 내부의 깊은 불변성, 업무상 안전한 재시도, 임의 애플리케이션 전체, 일반적인 refinement는 별도 계약이 필요하다. 복사 런타임 검사와 설치된 agent의 업그레이드·백그라운드 배포 검증도 구분한다.

기존 Architecture와 Order 그림은 원래 모델과 Pele 소스 버전을 유지한다. Alpha.4의 새 ReportCustody 예제는 실제 모델 소스로 연결하며, 수작업 그림을 생성 결과처럼 표시하지 않는다. [모델 시각화 가이드](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations)는 기존에 확인한 렌더링 범위를 유지한다.

## 고정된 소스 근거

- [Retained-operation 계약](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/retained-operation.md)
- [Artifact lifecycle](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/artifact-contract.md)
- [MCP 스키마와 handler](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/src/mcp.ts)
- [Build summary 스키마](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/src/build-report.ts)
- [TLC 실패 분류](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/src/tlc-failure.ts)
- [고정된 Claude feed](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/marketplaces/claude-code/alpha/darwin-arm64/marketplace.json)
- [Alpha.3부터 alpha.4까지의 변경](https://github.com/KimSeogyu/specification-guided-development/compare/35bdcce5e5acf8abc9d29dc269e315f728457642...2fc9b5247e003425bd7a161af8210e35d2643bfe)
