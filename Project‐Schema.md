# 프로젝트 스키마

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema-English)

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

**Alpha.4 추가 기능:** 이 문서는 기존에 고정한 소스 기준을 유지한다. 새 v2 연산 binding, 통제된 계약 비교, MCP 응답 변경과 artifact 준비 경로는 [payload 보존 연산과 계약 비교](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)에서 확인한다.

프로젝트 JSON은 사용할 명세 파일, 생성 대상, code binding을 지정한다. 전이 규칙은 TLA+에 두고 JSON에는 모델과 코드의 대응을 기록한다. 각 버전의 strict schema가 필드 구성을 검증한다.

`spec`, `config`, `application`, 참조 project 경로는 해당 project JSON을 기준으로 해석한다. v5의 source manifest는 application root를 기준으로 지정한다.

## 버전 선택

| 버전 | 필수 구조 | 용도와 제약 |
| --- | --- | --- |
| 1 | `name`, `spec`, `config`, `stateVariable`, `targets`, `binding` | 한 nonempty 문자열 상태 투영. `parent`는 시각화용 선택 항목 |
| 2 | `profile:"finite-owned"`, `name`, `spec`, `config`, `targets`, `binding.className` | full scalar state, 인자 없는 named action |
| 3 | `profile:"symbolic-owned"`, v2와 같은 외형 | 한 opaque domain의 입력 |
| 4 | `profile:"symbolic-owned"`, v2와 같은 외형 | 2–3개 독립 opaque domain, 고정 인자 순서 |
| 5 | `profile:"row-owned"`, `name`, `spec`, `config`, `application`, `targets`, `binding` | `binding.row`로 Rust Fact와 payload/provenance pair 연결 |
| 6 | `profile:"partition-fold"`, `name`, `application`, `targets`, `models`, `binding` | 별도의 top-level `spec/config` 대신 row/control/families 참조 |

`targets`는 `typescript`, `rust` 중 하나 이상이다. 생성 class 이름은 대문자로 시작하는 영숫자 이름이다. v5/v6의 `rustCrateMode`는 `standalone`(기본값) 또는 `workspace`이며 후자는 생성 Cargo manifest의 nested workspace 선언을 생략한다.

## v1 진단 binding

```json
{
  "version": 1,
  "name": "Order",
  "spec": "Order.tla",
  "config": "Order.cfg",
  "stateVariable": "state",
  "targets": ["typescript", "rust"],
  "binding": { "kind": "transition", "function": "transition" }
}
```

의존성을 검사하려면 binding을 다음과 같이 교체한다. 각 projected state를 정확히 한 번 매핑하고, 코드 경로는 checker에 전달한 application root 안의 상대 경로로 지정한다. `..`을 통한 parent traversal은 컴파일러가 거절한다.

```json
{
  "kind": "dependency",
  "modules": {
    "Handler": ["src/handler"],
    "Service": ["src/service"],
    "Gateway": ["src/gateway"]
  }
}
```

TLA+의 edge가 모듈 사이의 허용 import를 결정하며, 같은 mapped module 안의 import는 허용한다. Dependency 판단은 source와 target 모듈을 기준으로 하므로 action 이름과 무관하다. `parent: {"model":"Architecture","state":"Service"}`는 시각화에서 사용할 containment 위치를 지정한다.

## v3와 v4 입력

v3 [Fact 프로젝트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-merge/project.json)는 `version:3`, v4 [Envelope 프로젝트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-envelope/project.json)는 `version:4`로 구분한다. 입력의 이름·domain·순서는 TLA+ `Next`의 bounded binder에서 가져온다.

```tla
Next ==
  \E v \in Values, provenance \in Receipts:
    \/ Insert(v, provenance)
    \/ Same(v, provenance)
    \/ Clash(v, provenance)
```

v4의 action은 전체 binder 목록을 선언 순서대로 직접 받는다. 각 configured domain에는 최소 두 개의 서로 다른 untyped model atom을 넣고, domain 사이의 원소는 서로 분리한다. 컴파일러는 domain 공유와 dependent range를 지원 밖 구성으로 거절한다.

## v5 행 binding

v5는 `binding.row.version:1`, `profile:"rust-whole-row-v1"`를 사용한다.

- `source.manifest`: application 안의 Cargo manifest
- `source.module`: 분석할 정의 모듈의 `crate::...` 경로
- `source.facts[]`: 각 `name`, 공개 `rustPath`, 명시적 `metadata` 필드 목록
- `model.payloadInput`, `model.provenanceInput`: v4 모델의 두 입력
- `model.pairs`: 정확히 두 개의 `{name,payload,provenance}` complete-row 상태 역할

행 업데이트는 payload와 provenance를 같은 incoming row 또는 같은 old-state row에서 함께 가져온다. 출처를 섞으면 binding 검증이 실패한다. 생성 결과는 원래 TLA+ action ID를 사용하므로 별도의 `outcomes` 매핑은 schema에 포함하지 않는다. 실제 전체 설정은 [row-owned guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/row-owned.md), 스키마는 [row-binding-types.ts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding-types.ts)를 기준으로 한다.

## v6 조합

```json
{
  "version": 6,
  "profile": "partition-fold",
  "name": "FactPartition",
  "application": "../..",
  "targets": ["typescript", "rust"],
  "models": {
    "row": { "project": "fact-write.json" },
    "control": { "project": "partition-control.json" },
    "families": { "spec": "PartitionFamilies.tla", "operator": "PartitionFamilies" }
  },
  "binding": { "className": "FactPartitionMachine", "rustCrateMode": "workspace" }
}
```

row에는 같은 application을 가리키는 v5 프로젝트를, control에는 v2 프로젝트를 지정한다. 별도의 literal TLA definition에서 family별 key, symbol, time, dataset 어휘를 선언한다. 현재 calendar는 `utc-micros-nonnegative-day-v1`이다. 구체 제약은 [행과 파티션 소유권](Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership)에 설명한다.

## 프로젝트와 IR의 버전 대응

- v1 프로젝트의 projected automaton은 `version:1`이다.
- v2의 graph도 `version:1`이지만 `kind:"exact-finite"`로 구분한다.
- v3 프로젝트는 symbolic IR v1, v4/v5는 symbolic IR v2를 쓴다.
- mixed opaque/finite input은 library lowering의 `profile:"protocol"`로 생성하는 symbolic IR v3다. 지원 프로젝트 버전은 v1–v6으로 유지된다.
- v6는 row symbolic relation과 finite control을 묶은 partition plan이다.

근거: [v1 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/types.ts), [v2 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/finite-types.ts), [symbolic schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-types.ts), [v5 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding-types.ts), [v6 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-types.ts), [버전 분기](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts).
