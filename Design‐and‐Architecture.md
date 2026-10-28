# 설계와 아키텍처

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Design%E2%80%90and%E2%80%90Architecture-English)

**alpha.3 호환성:** 현재 릴리즈는 `sgd-build-summary-v2`와 `projected-tlc`를 사용하고, `src/resource-protocol.ts`와 전용 검증기 테스트를 제거했다. 아래 예제는 과거 소스 기준을 유지한다. [alpha.3 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903)를 확인하고 이전 API나 요약 형식을 현재 계약으로 사용하지 않는다.

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

**Alpha.4 추가 기능:** 이 문서는 기존에 고정한 소스 기준을 유지한다. 새 v2 연산 binding, 통제된 계약 비교, MCP 응답 변경과 artifact 준비 경로는 [payload 보존 연산과 계약 비교](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)에서 확인한다.

## 모델 규칙을 상태 소유권으로 연결하는 구조

SGD는 동작 규칙을 TLA+에 두고, binding으로 모델 이름과 코드 위치·타입을 연결한다. 허용 전이와 Same/Clash 분류는 모델에서 유도하므로 binding에는 별도의 전이표나 equality callback을 두지 않는다.

실행 프로필은 생성 코드가 소유한 현재 상태와 실제 입력으로 허용 여부를 판정한다. 개발자는 이 인터페이스를 기준으로 자료구조와 처리 흐름을 구성한다. v1은 다른 용도로 사용한다. 명시적인 전이 선언과 import를 검사하므로, 런타임 상태를 보호하려면 실행 프로필의 소유자를 연결해야 한다.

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

v3 이후의 입력 규칙은 SANY 의미 정보에서 원래 action을 내려 생성한다. 고정된 TLC DOT가 생략하는 action argument까지 보존하기 위한 구조다. 독립 oracle은 원래 TLA+ action을 호출해 구성된 모든 reachable state/input 조합을 비교하고, orbit 검사는 equality/copy 문법의 retained/fresh atom 등가 경우를 탐색한다.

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

- **TLC**는 작성한 모델을 선택한 유한 설정에서 검사한다. 요구사항의 포함 여부는 모델 리뷰에서 확인한다.
- **Schema와 lowering**은 지원 문법과 실행 가능성을 확인하고, 지원 밖 표현이나 모호한 전이를 거절한다.
- **생성 소유자**는 live state를 private하게 유지한다. 허용된 전이만 반영하며, 거절 시에는 기존 상태와 revision을 유지한다.
- **Rust 타입 경계**는 private state에 대한 직접 접근을 제한하고, sealed bound로 허용 타입을 고정한다. 이 계약은 safe Rust 호출자를 기준으로 한다.
- **TypeScript 런타임 경계**는 closure와 frozen 값으로 상태를 보호하고, module-local 인증으로 owner와 row의 출처를 확인한다.
- **소스 검사와 freshness**는 분석한 입력, 생성물, 검증 기록의 일치 여부를 확인하여 변경 후 재생성 시점을 알려준다.
- **native tests**는 실제 통합, 인코딩, 거절 후 상태, 부수 효과 등 모델 밖의 경계를 확인한다.

## 그래프를 읽을 때

v1 projected edge는 해당 전이를 허용한 concrete transition이 **하나 이상 존재함**을 나타낸다. `approved`나 잔액처럼 투영에서 빠지는 guard까지 유지하려면 모든 지원 변수를 보존하는 v2를 사용한다. Symbolic orbit의 `a0` 같은 이름은 각 상태 안에서 opaque atom을 대표하며, 상태가 바뀌면 대표 이름의 대응도 달라질 수 있다.

Pele의 점선 containment는 모델의 배치를, 노란 점선 transition card는 self-loop의 관찰 목록을 나타낸다. 따라서 상태를 셀 때는 실제 state node를 기준으로 읽는다. 모델 사이의 refinement는 별도의 erasure 검사로 확인한다.

Viewer는 모든 관찰과 원래 transition table을 유지한다. 처음 열거나 크기를 바꾸면 가로 폭에 자동으로 맞추며, 수동 zoom은 뷰별로 저장한다. Fit을 선택하면 해당 뷰가 자동 맞춤으로 돌아간다.

근거: [개발 방법](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/development-method.md), [compiler](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts), [symbolic lowering](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-lower.ts), [oracle](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/symbolic-witness.ts), [Pele 구현](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/visualize.ts), [viewer 회귀 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/visualize-controls.test.ts).
