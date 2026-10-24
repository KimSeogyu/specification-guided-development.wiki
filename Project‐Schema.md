# 프로젝트 스키마

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Project%E2%80%90Schema-English)

프로젝트 JSON은 명세 파일과 code binding을 선택한다. 지원하지 않는 필드는 strict schema에서 거절한다. 전이 규칙 자체를 JSON allowlist로 복제하지 않는다. `spec`, `config`, `application`, 참조 project 경로는 해당 project JSON을 기준으로 해석한다. v5의 source manifest는 application root 기준이다.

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

dependency binding은 다음처럼 교체한다. 각 projected state를 정확히 한 번 매핑하고, 코드 경로는 checker에 전달한 application root 기준으로 둔다. parent traversal은 허용하지 않는다.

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

허용 import edge는 TLA+가 결정한다. 같은 mapped module 안의 import는 허용되며 action 이름은 dependency 판단에 쓰이지 않는다. `parent: {"model":"Architecture","state":"Service"}`는 containment이지 refinement가 아니다.

## v3와 v4 입력

v3 [Fact 프로젝트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-merge/project.json)는 `version:3`, v4 [Envelope 프로젝트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/examples/fact-envelope/project.json)는 `version:4`로 구분한다. 입력의 이름·domain·순서는 TLA+ `Next`의 bounded binder에서 가져온다.

```tla
Next ==
  \E v \in Values, provenance \in Receipts:
    \/ Insert(v, provenance)
    \/ Same(v, provenance)
    \/ Clash(v, provenance)
```

v4는 각 action에 전체 binder 목록을 같은 순서로 직접 전달해야 한다. 각 configured domain은 최소 두 개의 서로 다른 untyped model atom을 가져야 한다. Domain끼리 겹치면 안 된다. 같은 domain을 두 binder가 공유하거나 dependent range를 쓰는 것은 지원하지 않는다.

## v5 행 binding

v5는 `binding.row.version:1`, `profile:"rust-whole-row-v1"`를 사용한다.

- `source.manifest`: application 안의 Cargo manifest
- `source.module`: 분석할 정의 모듈의 `crate::...` 경로
- `source.facts[]`: 각 `name`, 공개 `rustPath`, 명시적 `metadata` 필드 목록
- `model.payloadInput`, `model.provenanceInput`: v4 모델의 두 입력
- `model.pairs`: 정확히 두 개의 `{name,payload,provenance}` complete-row 상태 역할

입력과 old-state에서 payload/provenance를 따로 가져와 한 행으로 섞는 업데이트는 거절한다. `outcomes` 매핑은 없다. 생성 결과는 원래 TLA+ action ID를 보존한다. 실제 전체 설정은 [row-owned guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/row-owned.md), 스키마는 [row-binding-types.ts](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding-types.ts)를 기준으로 한다.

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

row는 같은 application을 가리키는 v5여야 한다. control은 v2여야 한다. family는 별도의 literal TLA definition이며 행별 key, symbol, time, dataset 어휘를 선언한다. 현재 calendar는 `utc-micros-nonnegative-day-v1`이다. 구체 제약은 [행과 파티션 소유권](Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership)에 설명한다.

## 프로젝트 버전과 IR 버전은 다르다

- v1 프로젝트의 projected automaton은 `version:1`이다.
- v2의 graph도 `version:1`이지만 `kind:"exact-finite"`로 구분한다.
- v3 프로젝트는 symbolic IR v1, v4/v5는 symbolic IR v2를 쓴다.
- mixed opaque/finite input은 library lowering의 `profile:"protocol"`과 symbolic IR v3다. **프로젝트 v7이 아니다.**
- v6는 row symbolic relation과 finite control을 묶은 partition plan이다.

근거: [v1 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/types.ts), [v2 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/finite-types.ts), [symbolic schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-types.ts), [v5 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding-types.ts), [v6 schema](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-types.ts), [버전 분기](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts).
