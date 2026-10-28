# 보장과 한계 및 로드맵

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English)

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

## 구현 방향

SGD의 구현 방향은 **보호할 상태와 데이터를 생성 코드가 소유하고, 허용된 API를 통해서만 다음 상태로 이동하게 하는 것**이다. 현재 실행 profile은 한 live object와 닫힌 데이터 fold에서 이 구조를 제공한다. 애플리케이션의 모든 잘못된 경로를 정적으로 표현 불가능하게 만드는 단계로 나아가려면 실제 source·resource·effect 경계까지 같은 소유 구조로 연결해야 한다.

이때 중심이 되는 것은 상태·입력·행·fold·resource의 생성과 소유 권한이다. 해시와 receipt, freshness 검사는 분석한 원본과 생성물이 계속 일치하는지 확인하는 보조 수단이다. 검사기를 추가하는 것만으로 우회 경로가 닫히지는 않으므로, 각 단계에서는 실제로 다음 권한을 얻는 API와 남아 있는 호출 경로를 함께 확인한다.

## 구현된 보장과 적용 범위

| 구현 | 현재 보장 범위 | 별도로 연결할 범위 |
| --- | --- | --- |
| v1 진단 | supplied files의 supported 선언/import | actual runtime state와 guard |
| v2 full owner | 모든 지원 scalar를 유지한 한 live object의 전이 | persistent entity identity, reset 방지 |
| v3/v4 symbolic owner | admitted equality/copy grammar의 actual input dispatch | 임의 TLA+·mutable object/custom equality |
| v5 row binding | audited native Eq와 complete row의 live relation | 모든 constructor precondition, all-target IO closure |
| v6 closed fold | row/control observation, count, ordering, refusal의 생성 runtime | 실제 loaded file, writer, transaction authority |
| source-scope | 발견된 target에 대한 작은 closed Rust 언어 | 일반 Rust 허용, 현재 전체 Parangsae coverage |
| codec recipe | selected codec/constructor closure와 captured inputs | 기존 Parquet compatibility, generated File owner |
| resource protocol | 필요한 source predicate와 추상 accepted/disabled relation | 실제 open/rename·durability·safe retry |

실행 보장의 환경 전제는 TypeScript의 trusted realm과 변경되지 않은 generated module, Rust의 safe caller와 명시된 toolchain·dependency trust다. Generated source나 global intrinsics를 악의적으로 바꾸는 상황은 이 계약 밖이며, 배포와 실행 환경에서 별도로 통제해야 한다. Source-scope와 codec의 재확인도 분석 단계 사이의 일반적인 입력 변경을 탐지하는 절차로서, atomic filesystem snapshot을 제공하는 범위까지 확장되지는 않는다.

## 지원 문법과 생성 조건

v2의 실행 profile은 모든 reachable state에서 종류가 일정한 string·Boolean·integer를 보존한다. 실행 코드를 생성하려면 초기 상태가 하나이고, 각 state/action에서 successor가 하나로 결정되어야 한다. Compound state, model value, parameterized executable action, 여러 initial state 또는 모호한 successor는 거절한다. 시각화를 위한 model-only 경로에서는 일부 nondeterminism을 그대로 살펴볼 수 있다.

v3/v4는 equality·membership·Boolean guard와 literal/input/old-state copy를 표현하는 제한된 문법을 사용한다. 임의 arithmetic·ordering·cardinality, mutable payload, CHOOSE, recursive/operator-valued helper, compound state, 일반 fairness/liveness가 필요하면 다른 모델링이나 profile 확장이 필요하다. 변수·action case·orbit/input case 한계에 도달한 검사는 부분 성공 대신 실패로 끝난다.

현재 symbolic 한계는 root 변수 12개, normalized action case 256개, orbit 10,000개다. Product/mixed orbit·oracle·erasure에는 250,000 attempted input case 한계도 적용한다. 자세한 문법과 profile별 file/AST 한계는 고정된 source reference에서 확인한다.

## 검증 결과를 읽는 기준

검증 결과는 다음과 같이 역할을 나눠 읽는다.

- **유한 모델과 symbolic 관계:** TLC의 두 atom finite instance는 구성된 모델을 확인하고, equality/copy orbit 검사는 지원 문법의 동등한 입력 경우를 다룬다. Orbit argument와 differential tests는 compiler의 machine-checked correctness proof와 구분한다.
- **모델 사이의 관계:** `refine`은 supplied IR의 initial/full projected state, enabled/disabled input, action 분류를 비교한다. 원래 source/TLC provenance와 실제 application adapter는 각 단계의 evidence로 연결한다. `parent`와 점선 containment는 모델 배치를 나타내며 refinement 관계는 별도로 검사한다.
- **실행과 관찰:** `prepare`는 소유자의 상태를 atomic하게 commit하기 위한 준비다. DB/file transaction은 통합 계층의 계약으로 다룬다. 성공한 no-change action도 관찰로 남고 revision을 증가시키므로 state stutter를 생략하지 않는다.
- **컬렉션과 저장소:** v6 finite controller는 관찰·종료·소비 관계를 다루고, map·batch·count의 구현은 generated runtime과 native tests로 확인한다. 임의 크기 컬렉션 전체에 대한 수학적 증명, 실제 loaded file과 writer의 권한은 별도 범위다.
- **실패한 외부 작업:** Write 결과가 불명확하면 unchanged bytes나 safe retry를 가정할 수 없다. `Replaced`는 성공 관찰을 기록하지만 power-loss durability는 추가 계약이 필요하다.

## 프로덕션 통합 현황

고정 SHA의 최신 [production-goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md)에는 Parangsae main의 네 collector Fact에 v6 fold와 required source/model verifier를 통합하고 SDK dependency maintenance cycle을 수행한 기록이 있다. SDK 예제에서 실제 애플리케이션 통합으로 진전한 단계다. Live collector 운영, stored data, trading readiness는 별도의 운영 검증 대상으로 관리한다.

현재 physical path, loading, writer/log dispatch는 일반 애플리케이션 코드에 남아 있다. 다음 구현은 selected dataset/symbol/day와 baseline의 실제 출처를 private native resource identity에 묶고, static codec/writer ownership과 coverage-before-write를 연결하는 단계다. 추가 target·alias·alternative sink를 통해 이 경계를 우회하는 경로도 함께 닫아야 한다.

## 다음 구현 단계

1. Actual selected File open/decode와 baseline을 생성 권한에 결합
2. Unbound fold를 실제 replacement·diagnostic·coverage와 연결하고 우회 writer/sink 제한
3. Codec output bootstrap/regeneration의 controlled expected-source 경계
4. 필요 범위의 persistent identity, 재시작, effect atomicity, isolation과 durability 계약
5. 실제 Parangsae feature 추가, requirement change, defect fix를 반복한 지속 가능한 유지보수
6. Installed Codex의 완전한 개발 loop와 기존 Desktop activation 확인 등 남은 host acceptance

Installed Claude의 단계별 finite-model workflow와 양쪽 plugin의 설치·MCP 실행 기록은 확보되어 있다. 동시에 import/source-profile 수정과 실패한 시도도 기록되어 있어, 이 증거는 개입을 포함한 현재 workflow의 상태를 보여 준다. 한 번에 안정적으로 완료되는 개발 경험과 지속 가능한 전체 application adoption은 남은 유지보수 시나리오를 통해 평가한다.

## 릴리즈 추가 기능: alpha.4

[Alpha.4](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)는 v2 동기 payload 보존 경계와 공개된 v3/v4 계약 비교를 추가한다. 비교에는 호출자가 준 baseline을 사용한다. 독립적인 baseline 선정, preservation gate, native 애플리케이션 전체 권한은 아직 확립되지 않았다. 일반 반환 시점의 payload 보존은 깊은 불변성, crash 내구성, 업무상 안전한 재시도와 구분한다.

이 추가 설명은 `2fc9b5247e003425bd7a161af8210e35d2643bfe`를 기준으로 한다. 위 프로필 설명은 이전 소스 기준을 유지한다. MCP 소비 코드는 기본 summary 응답과 typed TLC 실패 진단도 반영해야 한다.

## 문서를 갱신할 때

문서를 갱신할 때는 최신 `production-goal.md`와 실제 schema·generator·test를 기준으로 현재 상태를 확인한다. `implementation-plan.md`는 초기 prototype 기록이며, `production-plan.md`와 일부 profile guide에는 이전 milestone의 pending integration 표현이 남아 있다. 이 이력을 구분하면 이미 구현된 v6 fold와 아직 진행 중인 실제 storage authority를 일관되게 설명할 수 있다.

업데이트에는 source SHA, 실제 release 범위, 직접 실행한 검사와 읽기만 한 증거를 함께 기록한다. CI 결과도 해당 commit에 연결하여, 이전 성공 기록과 새 버전의 검증 상태를 구분한다.

근거: [현 목표](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md), [finite 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [symbolic 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/symbolic-owned.md), [product 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/product-inputs.md), [partition design](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-authority-design.md), [native pilot](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md), [검증 이력](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md).
