# 행과 파티션 소유권

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English)

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

v5와 v6는 v3/v4의 문자열 identity를 실제 애플리케이션 데이터에 연결하는 단계다. v5가 Rust Fact의 equality와 metadata를 포함한 완전한 행을 모델에 대응시키면, v6는 여러 행의 전이 결과를 하나의 닫힌 fold로 조합한다. 그 결과는 저장 전에 검토할 수 있는 **unbound data report**이며, 실제 파일을 읽고 쓰는 권한은 별도 경계에서 연결한다.

## v5가 해결하는 문제

실제 Fact equality가 `received_ts`를 제외하는 경우에는 값의 동일성과 원본 보존을 따로 다뤄야 한다. 모든 필드를 직렬화해 비교하면 기존 equality가 달라지고, 비교에서 빠진 필드를 버리면 최초 수신 시각이 사라진다. v5는 지원하는 Rust `PartialEq::eq`에서 payload identity `q`를 유도하고, equality가 생략하거나 정규화하는 원래 값은 provenance `p`에 보존한다.

지원 타입에 대한 binding은 `q(a)=q(b)`와 native Eq 결과가 일치하도록 구성한다. 인코딩은 필드의 타입·순서·길이를 구분하는 정확한 바이트 표현을 사용한다. 해시, `Debug`, Unicode normalization, JavaScript Number 변환은 equality 계산에 사용하지 않는다. 예를 들어 지원되는 Kline quotient는 schema 1과 2만 같은 payload class로 묶고, 실제 저장할 원래 schema는 provenance에 남긴다.

Binding은 모든 필드를 payload, provenance 또는 양쪽에 분류한다. 전이에서도 완전한 incoming row, 완전한 old row, 두 initial sentinel 중 하나를 함께 복사해야 하므로, 서로 다른 출처의 payload와 provenance를 섞은 업데이트는 검사에서 실패한다.

## Rust 행 소유자

생성 adapter는 분석 대상 애플리케이션의 private module로 포함하고 별도의 primitive authority crate와 연결한다. 다음은 이 모듈 경계 안에서 완전한 행을 소유자에 전달하고 결과를 조회하는 통합 예다.

```rust
let mut owner = adapter::FactOwner::<KlineFact>::new();
let effect = owner.write(incoming_row)?;
let stored = owner.stored();
let rejected = owner.rejected();
let snapshot = owner.read();
```

`FactOwner<T>`는 분석을 마친 concrete Fact에만 열려 있는 sealed bound를 사용한다. 임의의 `T: Eq`로 확장하는 대신, 생성 adapter가 확인한 표현과 equality를 그대로 따른다. Adapter는 encoding, cloning, 완전한 행 선택, source action 확인을 마친 후 원래 소유자에 묶인 primitive 준비를 commit한다. 이후에는 분석된 owned field를 이동하는 작업만 남도록 구성한다.

`WriteEffect`는 원래 모델의 action ID를 그대로 전달한다. Same/Clash를 별도의 결과로 재분류하는 설정을 두지 않아 호출자가 생성 정책을 다시 정의하는 일을 줄인다. 각 action의 업무상 의미는 모델 관계와 native behavior test를 통해 확인한다.

## TypeScript complete-row DTO

아래 `rawFields`에는 해당 Fact의 **원래 표현 필드를 모두** 넣어야 한다. 실제 사용 시에는 생성 package의 타입과 [native fixture](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/parangsae/crates/collector/src/funding_codec_tests.rs)를 참고해 객체를 구성한다. 이 코드는 API 사용 형태를 보여 주며, 생략된 필드를 채워야 실행할 수 있다.

```ts
const row = createKlineFactRow(rawFields);
const owner = createKlineFactOwner();
const result = owner.write(row);
const { stored, rejected, state } = owner.read();
```

행 factory는 모든 own data property를 검사한 뒤 복사해 frozen token을 만든다. i64는 `bigint`, u32는 허용 범위의 integer Number, enum은 허용된 variant 이름으로 표현한다. 잘못된 표현이나 accessor는 `TypeError`(`ROW303`)를 발생시키며, 이 예외 처리는 `write`의 result union과 구분한다. 소유자는 해당 Fact와 module instance의 private 인증을 통과한 token만 받아 복사본·위조·다른 Fact나 module의 token을 거절한다.

`write`는 성공 시 `{ok:true,effect,receipt}`, 실패 시 `{ok:false,reason,state}`를 반환한다. DTO는 분석된 표현을 검증하므로 native type이 허용하는 값에서 equality와 encoding이 일치한다. 다만 DTO의 표현 범위는 Rust `Symbol::new`, Qty/Amount 등의 생성자가 허용하는 범위보다 넓을 수 있다. 이러한 constructor 전제조건은 애플리케이션의 입력 검증에서 함께 다룬다.

근거: [v5 generator TS](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-typescript.ts), [v5 generator Rust](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-rust.ts), [row binding 검사](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding.ts), [row native tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/row-backends.test.ts).

## v6 닫힌 partition fold

v6는 v5 행 관계, v2 finite controller, 별도 TLA literal family metadata를 함께 검사해 fold를 생성한다. 생성 코드 안의 private row owner가 실제 전이 관찰을 private aggregate controller에 전달하므로, 호출자가 key function·equality·controller event·receipt·writer callback을 공급할 필요가 없다. 이 항목들은 public fold API의 인자에도 포함되지 않는다.

Family의 key는 서로 다른 raw i64 payload field 1–3개를 순서대로 묶은 값이다. symbol에는 exact string payload, time에는 exact i64 payload를 사용하며, nonnegative microsecond를 `86_400_000_000`으로 나눠 UTC day index를 계산한다. Fold는 baseline과 incoming의 모든 행이 같은 symbol/day에 속하는지 확인한다. 선택한 실제 파일이나 dataset과의 일치는 이 데이터 검사 이후의 resource binding에서 연결한다.

Rust에서는 fold가 반환한 닫힌 결과를 한 번 소비해 report를 얻고, native caller가 각 결과에 맞게 데이터를 처리한다. 아래 예는 application-specific `inspect` 함수 없이 분기를 직접 보여 준다.

```rust
let closed = adapter::fold_partition(baseline, incoming)?;
let report = closed.into_report()?;
match report {
    adapter::UnboundPartitionReport::Write { rows, counts, .. } => { /* 데이터 처리 */ }
    adapter::UnboundPartitionReport::Noop { rows, counts, .. } => { /* 데이터 처리 */ }
    adapter::UnboundPartitionReport::Refused { original, conflicts, counts, .. } => {
        /* 원본과 모든 충돌 관찰을 처리 */
    }
}
```

TypeScript는 Fact별 함수와 single-use frozen handle을 쓴다.

```ts
const row = createFundingFactRow(rawFields);
const folded = foldFundingFact({ baseline, incoming: [row] });
if (!folded.ok) throw new Error(folded.reason);
const consumed = folded.value.intoReport();
if (!consumed.ok) throw new Error(consumed.reason);
const report = consumed.value; // kind: Write | Noop | Refused
```

TypeScript 입력은 hole·accessor·추가 property가 없는 dense own-data 배열이어야 한다. 결과 handle은 private 인증과 소비 여부를 확인하므로 복사본·위조·잘못된 receiver·중복 소비를 거절한다. Rust는 `into_report(self)`에서 값을 소비하는 방식으로 같은 일회성 계약을 표현한다.

## 집계 의미

| 결과 | 반환 데이터 |
| --- | --- |
| `Write` | trial의 complete rows를 signed i64 tuple key 순서로 반환 |
| `Noop` | 원래 baseline의 순서와 중복까지 그대로 반환 |
| `Refused` | 원래 baseline, encounter 순서의 모든 stored/rejected 충돌 쌍, inserted=0 |

Baseline에 duplicate key가 있으면 마지막 행의 owner를 유지하되, 이 replay는 incoming count에 넣지 않는다. Incoming의 Same과 반복 Clash는 상태 변화 여부와 관계없이 각각 관찰로 반영한다. Refused 결과에서도 전체 unchanged count는 유지하고 inserted는 0으로 돌려, provisional insertion이 결과로 유출되지 않게 한다.

Counts는 overflow를 검사하는 u64이며 TypeScript에서는 bigint로 표현한다. TypeScript group은 `{symbol,dayIndex:bigint}` 또는 `null`이다. row·group·counter·control·close·consume 검사 중 하나라도 실패하면 전체 private trial을 폐기하고 성공 report를 반환하지 않는다.

유한 controller는 행 관찰과 종료·소비 순서를 담당하고, map·batch·count의 실제 처리는 생성된 collection runtime과 native tests로 검증한다. 생성 결과의 receipt는 이 데이터 처리 범위를 `storageAuthority:false`로 명시하며, 컬렉션 증명과 저장소 권한의 남은 경계는 로드맵에서 다룬다.

근거: [v6 guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-fold.md), [composition](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-composition.ts), [family contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-contract.ts), [TS fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-typescript.ts), [Rust fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-rust.ts), [TS tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-typescript.test.ts), [Rust tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-rust.test.ts).
