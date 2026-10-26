# SGD 0.3 알파 1

[English](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%901%E2%80%90English) · [홈](https://github.com/KimSeogyu/specification-guided-development/wiki/Home)

## 목적과 릴리즈 식별

SGD `v0.3.0-alpha.1`은 비동기 포트를 사용하는 TypeScript 도메인 생성을 추가하고, Rust 생성 및 이에 의존한 행·파티션 프로파일을 제거한다. 애플리케이션의 SDK를 교체하기 전에 마이그레이션 요건을 확인해야 한다. 릴리즈 게시만으로 기존 에이전트 세션이나 애플리케이션 의존성이 갱신되지는 않는다.

이 문서는 공개 저장소 **1431237867**의 릴리즈 **424448049**를 설명한다. 게시 시각은 **2026-10-26 15:54:02 UTC**이며, 태그는 커밋 `cff213dab3df15ef5ca4e172d49ef1e9c99960f7`을 직접 가리킨다. 아래 소스 링크는 이 커밋에 고정한다. [공식 릴리즈](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.1)에서 배포 파일을 확인한다.

## 주입 포트를 사용하는 비공개 도메인

도메인 바인딩은 TLA+ 모델에 이미 정의된 동작을 비공개 상태 소유자의 메서드와 주입 포트에 연결한다. 새로운 정책이나 전이를 추가하지 않는다. 생성된 도메인은 상태 머신을 클로저 안에 보관하고 일반 이벤트와 작업 메서드만 공개한다. 공개 `send()`는 작업 시작·완료 이벤트를 TypeScript 타입에서 제외하고 실행 시에도 거부한다. 생성 패키지는 도메인 파사드를 공개하며 내부 머신을 위한 패키지 하위 경로는 내보내지 않는다. 자세한 구조는 [도메인 가이드](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/docs/domain-code.md)와 [파사드 생성기](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/src/backends/domain-typescript.ts)를 참조한다.

작업 메서드는 시작 전이를 먼저 확정한 뒤 포트를 호출한다. 모델이 시작을 허용하지 않거나 시작과 완료에 필요한 두 번의 리비전 증가를 확보할 수 없으면 포트를 호출하지 않고 거부한다. 각 작업은 자신의 대기 상태를 소유한다. 그 작업의 시작 동작만 대기 상태에 진입할 수 있으며 성공·실패 동작만 빠져나올 수 있다. 완료 전이는 대기 상태가 아닌 곳에 도달해야 한다. 이 제약으로 같은 소유자가 대기하는 동안 재진입 호출이나 경쟁 작업이 다른 효과를 시작하지 못한다. [바인딩 검증기](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/src/domain-validation.ts)는 중복 역할과 잘못된 프로토콜을 거부한다.

포트의 실제 이행은 성공 전이를, 거부나 동기 예외는 실패 전이를 선택한다. 반환값의 업무 필드는 전이를 선택하지 않는다. 따라서 `kind`가 `failure`인 객체를 정상 이행해도 포트의 관측 결과는 이행이다. 결과는 원래 값과 오류를 `undefined`까지 보존한다. 내부 완료 전이가 예상과 달리 실패하면 `completion-rejected`가 관측된 결과를 보존한다.

포트는 객체 자신의 함수값 데이터 속성이어야 한다. 팩터리는 접근자와 상속 메서드를 거부하고 함수를 한 번만 캡처한다. 생성 후 의존성 속성을 교체해도 기존 도메인의 동작은 바뀌지 않는다. `this`가 필요한 메서드는 명시적으로 바인딩한다. 파사드·메서드·결과 래퍼·상태 스냅숏은 동결하지만 애플리케이션 페이로드는 별도로 취급한다.

## 빌드와 마이그레이션

도메인 생성에는 Node.js 22 이상, Java 17 이상, 고정된 TLC JAR와 Lean **4.35.0**을 사용한다. 도메인 예제는 프로젝트 버전 2의 `finite-owned` 프로파일을 사용한다. 빌드할 때 `--jar`와 `--lean`을 모두 지정하며 설치된 패키지에서는 `sgd build` 명령을 사용한다. 생성에 필요한 TypeScript **7.0.2**는 플러그인 런타임에 포함된다. 게시된 완전한 플러그인 아카이브의 대상은 macOS arm64이다. 실제 설치 절차는 [고정 버전 설치 가이드](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/docs/plugins.md)를 따른다.

현재 지원하는 프로젝트 형식은 **v1부터 v4까지**이며 생성 대상은 **TypeScript**이다. Rust 생성기와 분석기, 이에 의존한 v5 전체 행·v6 파티션 프로파일은 제거되었다. [대상 검증 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/tests/targets.test.ts)는 Rust 대상과 제거된 버전을 명시적으로 거부한다. 이 프로파일을 사용하는 애플리케이션은 마이그레이션이 끝날 때까지 이전 SDK를 유지한다. 이번 릴리즈에는 Rust 툴체인이나 Cargo가 필요하지 않다.

## 근거와 적용 한계

소스에서는 검증·생성·증명 단계가 분리되어 있음을 확인했다. TLC는 구성된 유한 모델을 검사한다. Lean은 숫자로 표현한 그래프의 직렬 작업 계약을 증명하며, 여기에는 완료 후속 상태의 유일성과 대기 상태 진입의 독점성이 포함된다. [Lean 프로토콜](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/proofs/domain/DomainProtocol.lean)과 [증명 실행기](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/src/domain-proof.ts)를 참조한다. 이 증명은 TypeScript 생성기, JavaScript 런타임, 외부 어댑터나 애플리케이션 모델의 정확성을 입증하지 않는다.

[네이티브 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/tests/domain-typescript.test.ts)는 실제 결과, 위조 이벤트, 재진입, 포트 캡처, 타입과 리비전 경계를 다룬다. [통합 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/tests/domain-compiler.test.ts)는 실제 TLC와 Lean을 요구하며 두 도구의 경로가 없으면 건너뛴다. 이번 Wiki 검토는 해당 소스를 읽었지만 테스트를 실행하지 않았다. 릴리즈 게시자는 필수 PR CI, 복사된 플러그인, 독립 추출한 아카이브와 생성 TypeScript 실행 검증이 통과했다고 보고한다. 이는 게시자가 보고한 결과이며 이번 검토의 신규 실행 결과는 아니다.

계약은 신뢰할 수 있는 JavaScript 런타임에서 변경하지 않은 생성 코드를 사용하는 하나의 메모리 내 객체에 적용한다. 팩터리를 다시 호출하면 별도의 소유자가 생긴다. 페이로드의 업무 필드는 복제·깊은 동결·검증하지 않는다. 포트 이행만으로 외부 효과의 원자성이나 내구성이 입증되지 않는다. 영속성, 장애 복구, 취소, 타임아웃, 자동 재시도와 최종 완료 보장은 이 프로파일의 범위 밖이다. 포트가 정착하지 않으면 작업은 대기 상태에 머문다.

## 별도의 Bend 실험

[Bend 실험](https://github.com/KimSeogyu/specification-guided-development/blob/cff213dab3df15ef5ca4e172d49ef1e9c99960f7/docs/bend-evaluation.md)은 설치형 플러그인의 생성 대상이 아니라 소스 체크아웃에서 실행하는 기능이다. Bend 2.0.39는 Lean 4.34.0으로 빌드한 BendTT 커널을 사용하므로 도메인 검증기와 구분한다. 유한 전이 법칙은 비공개 소유권을 만들지 않는다. 호출자가 상태를 직접 생성할 수 있으며 JavaScript FFI 입력에도 별도 검증이 필요하다. 운영 환경의 확장성은 주장하지 않는다.

이 페이지에는 새 Pele 출력을 제시하지 않는다. 기존 역사적 다이어그램은 원래 모델과 도구의 범위를 유지하며 새 도메인 구현의 검증 근거가 아니다.
