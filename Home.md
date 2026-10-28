# Specification Guided Development 기술 문서

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Home) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Home-English)

SGD는 통제된 TLA+ 모델에서 TypeScript 또는 Rust 도메인 코드를 생성하는 명세 기반 개발 도구이다. TLC로 모델을 확인하고 Lean으로 유한 연산 프로토콜을 검사한 뒤, 상태를 직접 소유하고 외부 효과에는 주입된 포트를 사용하는 도메인 객체를 생성한다. 객체는 모델의 전이로 연산을 허용하고 포트의 실제 이행 또는 거부 결과로 완료 전이를 선택한다.

현재 문서의 기준은 2026-10-28에 공개된 [v0.3.0-alpha.3](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.3)이며, 소스 커밋은 `5c86aa0f8776ba81e94e7031572d7b5f0be5c5df`이다. 이번 릴리즈는 빌드 요약 스키마를 바꾸고 사용하지 않는 리소스 프로토콜 검증기를 제거한다. alpha.2에서 추가한 `binding.domain` 기반 v2 finite-owned Rust 도메인은 유지한다. 프로젝트 스키마 v1부터 v4까지의 TypeScript 대상은 유지하며, 이전 Rust 분석기와 v5 행·v6 파티션 프로필은 복원하지 않는다.

## 읽는 순서

| 목적 | 문서 |
| --- | --- |
| 빌드 요약 스키마와 리소스 API 변경 확인 | [0.3 alpha.3 호환성 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903) |
| 새 도메인 구조와 이관, 증명 범위 이해 | [0.3 alpha.2 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902) |
| 에이전트별 패키지 선택과 갱신 | [네이티브 플러그인](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins) |
| TLC와 Lean을 사용한 도메인 빌드 재현 | [고정 소스 빠른 시작](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/README.md#generate-a-typescript-domain) |
| 포트와 연산 바인딩 설정 | [고정 소스 도메인 계약](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/domain-code.md) |
| 변경과 생성 코드 동작 검증 | [고정 소스 검증 안내](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/verification.md) |
| 별도 순수 코어 실험 평가 | [Bend 평가](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/bend-evaluation.md) |

## 현재 구조와 범위

보호할 상태는 호출자가 변경하는 필드가 아니라 생성 도메인 내부에 둔다. 공개 API에서는 내부 시작·완료 액션을 제외한다. 중앙의 동적 가드는 허용된 전이를 선택하고, 대기 상태 격리와 리비전 예약은 한 객체 안에서 연산이 겹치거나 호출자가 완료 결과를 위조하는 경로를 제한한다. 실제 효과는 주입된 어댑터가 수행하며 그 이행 또는 거부가 모델의 결과를 결정한다.

| 프로필 | 역할 |
| --- | --- |
| v1 소스 검사 | 선언된 전이와 모듈 의존성을 진단한다. 상태를 직접 소유하는 구조는 아니다. |
| v2 finite-owned | 지원하는 유한 상태 전체를 소유한다. 도메인 바인딩을 사용하면 주입된 포트와 검사된 유한 연산 프로토콜을 연결한다. Rust는 비동기 포트와 payload를 보유하는 동기 소유자를 지원한다. |
| v3 symbolic-owned | 검증한 equality/copy 관계로 한 opaque 입력 도메인을 지원한다. |
| v4 symbolic-owned | 독립적인 opaque 입력과 payload/provenance 구분을 유지한다. |

Rust 생성에는 Rust 1.92.0과 이에 맞는 rustfmt가 필요하다. 비동기 소유자는 `Ports`를 사용하고, 동기 소유자는 `SyncPorts`를 사용해 소유자를 소비하는 추출 시점까지 payload를 보유한다. `binding.rust.retainedVariable`은 이 보유 상태를 모든 도달 가능한 모델 상태에서 참인 Boolean에 연결하고, payload를 보유하지 않는 비동기 소유자를 제외한다.

Lean이 검사하는 대상은 유한 프로토콜이며 TypeScript·Rust 생성기, 산출물 검사기, formatter, 언어 런타임, 외부 어댑터 구현 자체는 아니다. 소유권은 살아 있는 객체 하나의 범위이다. 영속성, 장애 후 복구, 물리적 효과의 정확성, 효과의 원자성, 애플리케이션 전체 적용은 별도 근거가 필요하다. Bend 실험은 순수 코어를 생성하며 private 상태 소유자, 비동기 실행기 또는 설치형 플러그인 대상이 아니다.

## 이전 가이드와 모델 그림

기존 compiler-profile 가이드는 고정된 예제를 재현할 수 있도록 정식 URL에 보존한다. 아래 문서는 과거 버전의 설명이며 현재 지원표가 아니다. 이전 Rust, 행, 파티션, 폐기된 로드맵의 지침은 0.3.0-alpha.2의 새 Rust 도메인 대상을 설명하지 않는다. 영향을 받는 애플리케이션은 이관 계획을 마련할 때까지 기존 SDK 버전을 유지한다.

- [이전 빠른 시작](https://github.com/KimSeogyu/specification-guided-development/wiki/Quickstart), [설계](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture), [프로젝트 스키마](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema), [생성 API](https://github.com/KimSeogyu/specification-guided-development/wiki/Generated%E2%80%90APIs).
- [이전 행·파티션 소유권](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership), [소스·리소스 프로필](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles), [검증](https://github.com/KimSeogyu/specification-guided-development/wiki/Verification%E2%80%90and%E2%80%90Development), [출력·문제 해결](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting), [과거 보장·로드맵](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees).
- [0.2 alpha.4 통합](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)은 해당 릴리즈의 소스 기준을 유지한다.
- [Pele 모델 그림](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations)은 원래 모델과 렌더러 소스를 유지한다. 0.3.0-alpha.1에서 저장된 viewer 파일은 제거되었지만 고정 커밋 링크는 재현용으로 남는다. 이번 릴리즈의 새 그림을 생성한 것으로 표시하지 않는다.

플러그인 릴리즈 번호와 프로젝트 스키마 버전은 별개이다. 릴리즈를 공개해도 애플리케이션의 SDK pin이나 실행 중인 에이전트 세션은 자동으로 바뀌지 않는다.

## 현재·과거 가이드의 용어

| 용어 | 이 Wiki에서의 의미 |
| --- | --- |
| Owner 소유자 | 보호된 상태를 보관하고 허용된 전이 메서드를 제공하는 생성 객체 |
| Binding 바인딩 | 모델 이름을 코드 위치나 타입에 대응시키는 데이터 |
| Profile 프로필 | 지원하는 모델 표현, 소스 표현, 보장의 집합 |
| IR 중간 표현 | 컴파일러가 단계 사이에서 사용하는 표현 |
| Transition receipt 전이 기록 | 제안된 전이나 완료된 전이의 관찰 기록 |
| Provenance 출처 정보 | 원본에 관한 정보다. 소스 파일, 도구, 행에 보존하는 metadata를 가리킬 수 있다. |
| Fold 폴드 | baseline 행과 incoming 행을 처리하는 생성 연산 |
| Oracle 오라클 | 원래 TLA+ action을 호출하는 독립 비교 |
| Orbit 궤도 | opaque atom의 이름만 다른 상태들의 집합 |
| Erasure 소거 | 필요한 동작을 보존하면서 concrete model을 abstract model에 대응시키는 매핑 |
| Freshness check 최신성 검사 | 저장된 출력과 현재 입력에서 새로 생성한 stable artifact를 비교하는 검사 |
| Storage authority 저장 권한 | 실제 resource의 로딩과 변경을 통제하는 권한 |
