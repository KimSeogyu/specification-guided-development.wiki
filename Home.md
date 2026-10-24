# Specification Guided Development 기술 문서

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Home) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Home-English)

Specification Guided Development(SGD)는 **TLA+로 정의한 동작 규칙을 TypeScript와 Rust 구현에 연결하는 명세 기반 개발 도구**다. 도구가 지원하는 프로필에 따라 모델을 검사한 뒤 상태 소유자와 소스 검사를 생성한다. 애플리케이션은 생성된 인터페이스를 통해 보호된 상태를 변경한다.

실행 프로필의 중심은 상태를 생성 코드 안에 두는 구조다. 소유자는 현재 상태와 입력으로 전이를 선택하고 허용된 결과를 반영한다. 행과 파티션 프로필은 이 구조를 실제 Rust Fact와 여러 행의 처리까지 확장한다.

## 읽는 순서

| 목적 | 문서 |
| --- | --- |
| 네이티브 패키지 선택과 업데이트 확인 | [네이티브 플러그인](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins) |
| 10분 안에 모델에서 실행 API까지 확인 | [빠른 시작](Quickstart) |
| 왜 이런 구조인지, 컴파일러가 어디서 무엇을 검사하는지 | [설계와 아키텍처](Design%E2%80%90and%E2%80%90Architecture) |
| 사용할 버전과 JSON 설정 선택 | [프로젝트 스키마](Project%E2%80%90Schema) |
| TypeScript와 Rust 소유자 사용 | [생성 API](Generated%E2%80%90APIs) |
| 실제 Fact와 여러 행을 다루는 방법 | [행과 파티션 소유권](Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership) |
| Rust 소스 분석, codec, 추상 resource 지원 | [소스와 리소스 프로필](Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles) |
| 변경·테스트·CI 절차 | [검증과 개발](Verification%E2%80%90and%E2%80%90Development) |
| 생성물 관리와 실패 진단 | [출력과 문제 해결](Output%E2%80%90and%E2%80%90Troubleshooting) |
| 구현된 보장과 아직 없는 보장 | [한계와 로드맵](Roadmap%E2%80%90and%E2%80%90Guarantees) |

## 용어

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

## 현재 지원 범위

| 프로젝트 | 역할 | 핵심 입력 | 생성 결과 |
| --- | --- | --- | --- |
| v1 | 전이 선언·모듈 의존성 진단 | 한 문자열 변수로 투영한 TLC 그래프 | TS/Rust checker |
| v2 `finite-owned` | 전체 유한 상태 소유 | 모든 지원 scalar 변수의 concrete state | private 상태와 `read`/`send` |
| v3 `symbolic-owned` | 한 opaque 데이터 입력 | SANY equality/copy 관계 | 실제 입력으로 action을 선택하는 소유자 |
| v4 `symbolic-owned` | 독립 payload/provenance 입력 | 서로 다른 nominal domain 2–3개 | 고정 인자 API와 complete state |
| v5 `row-owned` | 실제 Rust Fact 전체 행 | audited Eq, getter, metadata와 v4 관계 | sealed Rust 행 소유자 / 인증된 TS DTO |
| v6 `partition-fold` | 닫힌 컬렉션 fold | v5 행 + v2 제어 + literal family metadata | 한 번 소비하는 **unbound** report |

Library와 helper는 mixed opaque/finite input, 추상 resource protocol, closed Rust source scope, native codec recipe를 제공한다. 이 기능은 프로젝트 v1–v6과 별도의 API로 사용한다. 실제 로딩·writer·재시작과 전체 소스 경로의 통합 계획은 [보장과 로드맵](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees)에 정리했다.

## 기준과 릴리즈

Compiler profile 가이드는 확인한 소스 **`67514ec9be6ac1279f6060c5c33dc74f54557923`**를 기준으로 유지한다. 해당 문서의 링크와 빠른 시작의 checkout도 이 버전에 고정한다. 프로젝트 JSON 버전(v1–v6), symbolic IR 버전(v1–v3), 플러그인 릴리즈 버전은 별도의 번호다.

이 Wiki가 다루는 최신 릴리즈는 2026-10-24에 공개된 [**v0.2.0-alpha.3**](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.3)이며, 커밋은 **`35bdcce5e5acf8abc9d29dc269e315f728457642`**다. 읽기 전용 런타임 업데이트 확인과 완전한 Claude Code ZIP 패키지가 추가되었다. 명령, archive 선택, 설치 경계는 [네이티브 플러그인과 릴리즈 갱신](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins)에 정리했다.

Alpha.2에는 기존 가이드에서 설명한 구조화된 stale-output 진단과 Pele 자동 Fit이 포함되었다. Alpha.3에서는 해당 모델·렌더링 구성 요소가 바뀌지 않았다. 각 문서는 주제별 소스 버전을 명시하며, 설치한 archive의 동작은 해당 릴리즈를 기준으로 확인한다.

근거: [alpha.3 릴리즈](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.3), [alpha.2부터 alpha.3까지의 변경](https://github.com/KimSeogyu/specification-guided-development/compare/528443351deeb944a308cfca39a1d6e55b3753c8...35bdcce5e5acf8abc9d29dc269e315f728457642), [core compiler 기준](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts).


## 실제 모델 그림

[Pele 모델 그림](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations)에서 커밋된 Architecture와 Order 예제를 볼 수 있다. 각 그림에는 렌더링한 모델과 소스 버전을 함께 표시했다.
