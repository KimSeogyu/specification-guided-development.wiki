# 보장과 한계 및 로드맵

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Roadmap%E2%80%90and%E2%80%90Guarantees-English)

## 가장 중요한 구분

**규칙을 위반한 상태 전이를 소유자 안에 commit할 수 없게 하는 것**과 **애플리케이션의 모든 잘못된 경로가 정적으로 표현 불가능한 것**은 다르다. 현재 SGD는 전자에 대한 제한된 실행 profile을 제공하고, 후자를 위해 실제 source·resource·effect 경계를 이어 가는 중이다.

해시, receipt, checker의 checker를 늘리는 것만으로 그 간격이 사라지지 않는다. 실제 상태·입력·row·fold·resource를 누가 만들고 소유하며, 어떤 API만 다음 권한을 얻는지가 핵심이다. freshness는 그 구조가 원본과 어긋나지 않았는지 확인하는 보조 장치다.

## 지금 주장할 수 있는 것

| 구현 | 정확한 보장 범위 | 따라오지 않는 보장 |
| --- | --- | --- |
| v1 진단 | supplied files의 supported 선언/import | actual runtime state와 guard |
| v2 full owner | 모든 지원 scalar를 유지한 한 live object의 전이 | persistent entity identity, reset 방지 |
| v3/v4 symbolic owner | admitted equality/copy grammar의 actual input dispatch | 임의 TLA+·mutable object/custom equality |
| v5 row binding | audited native Eq와 complete row의 live relation | 모든 constructor precondition, all-target IO closure |
| v6 closed fold | row/control observation, count, ordering, refusal의 생성 runtime | 실제 loaded file, writer, transaction authority |
| source-scope | 발견된 target에 대한 작은 closed Rust 언어 | 일반 Rust 허용, 현재 전체 Parangsae coverage |
| codec recipe | selected codec/constructor closure와 captured inputs | 기존 Parquet compatibility, generated File owner |
| resource protocol | 필요한 source predicate와 추상 accepted/disabled relation | 실제 open/rename·durability·safe retry |

TypeScript는 trusted realm과 변경되지 않은 generated module, Rust는 safe caller와 명시된 toolchain/dependency trust가 전제다. 생성 소스를 악의적으로 교체하거나 global intrinsics를 바꾸는 공격을 실행 owner만으로 막는다는 주장은 하지 않는다.

## 지원하지 않으면 거절한다

v2는 안정된 scalar kind의 string/Boolean/integer만 지원한다. compound state, model value, parameterized executable action, 여러 initial state, 한 state/action의 서로 다른 successor는 executable generation에 사용할 수 없다. model-only inspection은 일부 nondeterminism을 유지할 수 있다.

v3/v4는 equality·membership·Boolean guard와 literal/input/old-state copy를 중심으로 하는 제한된 문법이다. 임의 arithmetic/ordering/cardinality, mutable payload, CHOOSE, recursive/operator-valued helper, compound state, 일반 fairness/liveness는 이 profile의 대상이 아니다. 변수와 action case, orbit/input case 수에 제한이 있으며 한계에 도달하면 부분 성공 대신 실패한다.

현재 일반 symbolic 한계는 root 변수 12개, normalized action case 256개, orbit 10,000개다. product/mixed orbit·oracle·erasure는 250,000 attempted input case 한계도 적용한다. 상세한 grammar와 각 profile의 별도 file/AST 한계는 고정 source reference에서 확인한다.

## 모델과 구현을 섞어 과장하지 않기

- TLC의 두 atom finite instance와 equality/copy orbit argument는 다른 증거다.
- Orbit argument·differential tests는 compiler에 대한 machine-checked correctness proof가 아니다.
- `refine`은 supplied IR의 initial/full projected state, enabled/disabled input과 action 분류를 검사한다. 원래 source/TLC provenance나 actual application adapter는 따로 필요하다.
- `parent` containment와 그림의 점선은 refinement가 아니다.
- `prepare`는 소유자의 atomic state commit 준비이지 DB/file transaction이 아니다.
- 성공한 no-change action은 관찰이며 revision을 올린다. state stutter를 observation 부재로 지우지 않는다.
- 실패한 Write 뒤의 결과 불명은 unchanged bytes가 아니다. 기록된 `Replaced`도 power-loss durability가 아니다.

## 프로덕션 목표의 현재 위치

고정 SHA의 최신 [production-goal](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md)은 Parangsae main에서 네 collector Fact의 v6 fold와 required source/model verifier가 통합되었고, SDK dependency maintenance cycle을 수행했다고 기록한다. 이는 SDK 안의 예제만 있는 단계보다 진전된 상태다. 이 Wiki는 그 기록을 설명하며 Parangsae의 live collector·stored data·trading readiness를 새로 검증했다고 주장하지 않는다.

같은 기록은 실제 physical path, loading, writer/log dispatch가 여전히 unbound application code임을 명시한다. 다음 경계는 selected dataset/symbol/day와 baseline의 실제 origin, private native resource identity, static codec/writer ownership, coverage-before-write, 추가 target·alias·alternative sink의 폐쇄다.

## 완료되지 않은 항목

1. Actual selected File open/decode와 baseline을 생성 권한에 결합
2. Unbound fold를 실제 replacement·diagnostic·coverage와 연결하고 우회 writer/sink 제한
3. Codec output bootstrap/regeneration의 controlled expected-source 경계
4. 필요 범위의 persistent identity, 재시작, effect atomicity, isolation과 durability 계약
5. 실제 Parangsae feature 추가, requirement change, defect fix를 반복한 지속 가능한 유지보수
6. Installed Codex의 완전한 개발 loop와 기존 Desktop activation 확인 등 남은 host acceptance

Installed Claude의 staged finite-model workflow와 양쪽 plugin의 설치·MCP evidence는 있지만, 기록에는 import/source-profile repair와 실패한 시도도 남아 있다. 이를 single-pass reliability 또는 전체 application adoption으로 바꾸어 말하지 않는다.

## 문서를 갱신할 때

최신 `production-goal.md`, 실제 schema·generator·test를 우선한다. `implementation-plan.md`는 초기 prototype 기록이며 `production-plan.md`, 일부 profile guide의 pending integration 문구는 이전 milestone의 맥락을 포함한다. 현재 v6 구현을 “아직 fold가 없다”로 되돌리거나 추상 resource 지원을 “저장 권한 완성”으로 앞당기지 않는다.

각 업데이트에서 source SHA, 실제 release 범위, 실행한 검사와 읽기만 한 증거를 함께 갱신한다. 전체 재검증 없이 이전 CI 성공을 새 commit의 성공으로 쓰지 않는다.

근거: [현 목표](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md), [finite 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/finite-owned.md), [symbolic 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/symbolic-owned.md), [product 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/product-inputs.md), [partition design](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-authority-design.md), [native pilot](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/native-parangsae-pilot.md), [검증 이력](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/verification.md).
