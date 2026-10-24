# 설계와 아키텍처

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture-English)

## 목표는 권한이 없는 변경 경로를 줄이는 것

SGD의 규칙은 TLA+에 둔다. binding은 모델의 이름과 코드 위치·타입의 대응을 기록한다. binding 안에 허용 전이, 임의의 Same/Clash 분류, equality callback을 다시 적으면 모델과 다른 두 번째 정책이 생긴다.

실행 프로필은 상태를 생성 코드 안에 소유하고, 실제 현재 상태와 입력으로 허용 여부를 판정한다. 개발자는 구현 방법을 선택하되 보호된 상태를 임의로 주입할 수 없다. 반면 v1은 명시적으로 작성한 선언이나 import를 검사한다. 선언을 지웠다고 런타임 보호가 유지되는 방식이 아니므로 둘을 구분한다.

## 파이프라인

```text
요구사항과 실패 사례
  └─ TLA+ 모델 + TLC 설정 + project binding
       ├─ v1: TLC DOT → projected automaton → 선언/import checker
       ├─ v2: controlled TLC → full scalar graph → private owner
       └─ v3–v5: controlled SANY/TLC
            → semantic XML → equality/copy IR
            → symbolic orbit 검사 + original-action finite oracle
            → primitive owner 또는 source-bound complete-row owner

v6: v5 행 관계 + v2 finite controller + TLA family metadata
    → 검증된 composition → private fold → single-use unbound report

같은 IR → Pele 그래프, transition table, offline HTML
애플리케이션 연결 → native typecheck/test/CI → 다음 요구 변경
```

v3 이후에는 DOT로 generic 입력 규칙을 추측하지 않는다. 고정된 TLC DOT는 action argument를 보존하지 않으므로 SANY 의미 정보에서 원래 action을 내린다. 독립 oracle은 원래 TLA+ action을 호출해 구성된 모든 reachable state/input 조합을 비교한다. orbit 검사는 별도로 equality/copy 문법에서 retained/fresh atom의 등가 경우를 탐색한다.

## 소스 지도

| 소스 | 책임 |
| --- | --- |
| `src/cli.ts`, `src/mcp.ts` | CLI와 stdio MCP의 입력·오류 경계 |
| `src/compiler.ts` | 버전별 schema 선택, 검증·backend·출력 조합 |
| `src/dot.ts`, `src/tlc.ts` | v1 투영 및 TLC 경로 |
| `src/finite-tlc.ts`, `finite-dot.ts`, `finite-types.ts` | controlled 실행, full scalar graph, 실행 가능성 |
| `src/sany-xml.ts`, `symbolic-lower.ts` | 의미 UID 해석과 지원 문법 lowering |
| `src/symbolic-semantics.ts`, `symbolic-witness.ts` | orbit와 finite input oracle 비교 |
| `src/symbolic-refinement.ts` | supplied IR 사이 enabled-input erasure |
| `src/row-binding.ts`, `tools/rust-bindings` | native Eq와 complete-row representation 분석 |
| `src/partition-contract.ts`, `partition-composition.ts` | literal family와 전체 행/제어 계약 |
| `src/backends/` | TypeScript·Rust의 진단/finite/symbolic/row/partition 생성 |
| `src/resource-protocol.ts`, `codec-recipe.ts` | 별도 추상 protocol와 source recipe API |
| `src/managed-output.ts`, `output-check.ts` | owned 출력, recovery, freshness 진단 |
| `src/visualize.ts` | Pele 및 오프라인 model explorer |

## 검증과 소유권의 역할 분담

- **TLC**는 선택한 유한 설정에서 모델을 검사한다. 모델에 빠진 요구사항을 만들어 주지는 않는다.
- **schema와 lowering**은 지원하지 않는 표현·모호성을 거절한다. 불명확한 것을 허용 전이로 취급하지 않는다.
- **생성 소유자**는 자신의 live state를 private하게 유지한다. 거절된 입력은 상태·revision을 바꾸지 않는다.
- **Rust 타입 경계**는 private field와 sealed bound를 직접 만들 수 없게 한다. 안전한 호출자가 전제다.
- **TypeScript 런타임 경계**는 closure, frozen 값, module-local 인증을 사용한다. 구조적 타입만으로는 객체의 출처를 증명하지 않는다.
- **소스 검사와 freshness**는 분석한 입력과 생성물이 맞는지 확인한다. 해시가 같다고 의미적 동치나 writer 권한이 생기지는 않는다.
- **native tests**는 실제 통합, 인코딩, 거절 후 상태, 부수 효과 등 모델 밖의 경계를 확인한다.

## 그래프를 읽을 때

v1 projected edge는 그 전이를 허용한 concrete transition이 **하나 이상 있었다**는 뜻이다. 생략된 `approved`, 잔액 등의 guard가 보존되었다는 뜻이 아니다. v2는 모든 지원 변수를 유지한다. symbolic orbit의 `a0` 같은 이름은 상태별 대표자이며 전역 객체 ID가 아니다.

Pele의 점선 containment는 배치를 나타낼 뿐 refinement가 아니다. 노란 점선 transition card는 self-loop annotation이지 추가 모델 상태가 아니다. 모든 관찰과 원래 transition table은 유지된다. 현재 main의 viewer는 처음과 resize 때 가로 폭에 자동으로 맞추며, 수동 zoom은 뷰별로 유지하고 Fit으로 자동 모드에 돌아간다.

근거: [개발 방법](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [compiler](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts), [symbolic lowering](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-lower.ts), [oracle](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-witness.ts), [Pele 구현](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/visualize.ts), [viewer 회귀 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/visualize-controls.test.ts).
