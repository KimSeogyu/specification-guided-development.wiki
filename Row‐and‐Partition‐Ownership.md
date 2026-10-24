# 행과 파티션 소유권

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Row%E2%80%90and%E2%80%90Partition%E2%80%90Ownership-English)

v3/v4의 immutable identity만으로 실제 Fact의 equality나 metadata 보존이 저절로 증명되지는 않는다. v5는 native row representation과 모델을 연결하고, v6는 여러 행의 결과를 닫힌 fold로 조합한다. 두 단계 모두 **저장소 writer 권한과는 별개**다.

## v5가 해결하는 문제

실제 Fact equality가 `received_ts`를 제외한다면 모든 필드를 serialize해서 비교하는 방식은 계약을 바꾼다. 반대로 equality에 없는 필드를 버리면 최초 수신 시각을 보존할 수 없다. v5는 지원하는 Rust `PartialEq::eq`에서 payload identity `q`를 유도하고, 빠지거나 정규화되는 원래 값은 provenance `p`에 남긴다.

지원된 타입에서 의도한 법칙은 `q(a)=q(b)`와 native Eq 결과가 일치하는 것이다. 인코딩은 typed, ordered, length-delimited exact bytes다. 해시, `Debug`, Unicode normalization 또는 JavaScript Number 변환으로 equality를 정의하지 않는다. 지원된 Kline quotient는 schema 1/2만 같은 payload class로 취급하되 원래 schema는 provenance에 남긴다.

모든 필드는 payload, provenance 또는 양쪽에 분류되어야 한다. 모델 업데이트도 complete incoming row, complete old row, 또는 두 initial sentinel을 함께 복사해야 한다. 서로 다른 출처의 payload/provenance를 섞는 것은 실패한다.

## Rust 행 소유자

audited application 안에 generated adapter를 private module로 넣고 별도 primitive authority crate를 연결한다. 다음은 해당 private module 경계 안의 통합 형태다.

```rust
let mut owner = adapter::FactOwner::<KlineFact>::new();
let effect = owner.write(incoming_row)?;
let stored = owner.stored();
let rejected = owner.rejected();
let snapshot = owner.read();
```

`FactOwner<T>`의 bound는 분석된 concrete Fact만 허용하는 sealed bound다. 임의의 `T: Eq`가 아니다. encoding, cloning, complete-row 선택, source action 확인을 모두 끝낸 뒤 원래 owner에 묶인 primitive 준비를 commit한다. commit 뒤에는 audited owned field 이동만 남는다.

`WriteEffect`는 실제 source action ID를 보존한다. Same/Clash를 임의로 다른 결과에 매핑하는 설정은 없다. 다만 action 이름이 business meaning까지 증명하는 것은 아니므로 모델 관계와 native behavior test가 필요하다.

## TypeScript complete-row DTO

아래 `rawFields`는 해당 Fact의 **모든 원래 표현 필드**를 가진 객체를 뜻한다. 생성 package가 노출하는 타입과 실제 [native fixture](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/parangsae/crates/collector/src/funding_codec_tests.rs)를 확인해야 하며 임의 생략 필드가 있는 runnable sample은 아니다.

```ts
const row = createKlineFactRow(rawFields);
const owner = createKlineFactOwner();
const result = owner.write(row);
const { stored, rejected, state } = owner.read();
```

행 factory는 잘못된 representation에 `TypeError`(`ROW303`)를 던진다. `write`와 같은 result union이 아니다. i64는 `bigint`, u32는 범위 안 integer Number, enum은 허용된 variant 이름이다. factory는 exact own data properties를 복사하여 frozen token을 만들고 accessor를 거절한다. owner는 해당 Fact와 module instance의 private 인증에 통과한 row만 받는다. 복사·위조·다른 Fact·다른 module의 token은 거절한다.

`write` 성공은 `{ok:true,effect,receipt}`, 실패는 `{ok:false,reason,state}`다. DTO는 audited representation을 검증할 뿐 Rust `Symbol::new`, Qty/Amount 등의 모든 constructor 전제조건을 구현하지 않는다. native type에서 허용되는 값에 대한 equality/encoding 일치와 더 넓은 DTO 표현 범위를 구분한다.

근거: [v5 generator TS](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-typescript.ts), [v5 generator Rust](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/row-rust.ts), [row binding 검사](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/row-binding.ts), [row native tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/row-backends.test.ts).

## v6 닫힌 partition fold

v6는 v5 행 관계, v2 finite controller, 별도 TLA literal family metadata를 함께 검증한다. 호출자가 key function, equality, controller event, receipt, writer callback을 주지 않는다. 생성 코드가 private row owner의 실제 observation을 private aggregate controller에 전달한다.

Family당 key는 순서가 있는 서로 다른 raw i64 payload field 1–3개다. symbol은 exact string payload, time은 exact i64 payload다. 지원 calendar는 nonnegative microsecond를 `86_400_000_000`으로 나눈 UTC day index다. 모든 baseline/incoming 행이 같은 exact symbol/day를 가져야 한다. 이는 제공된 데이터 안의 일관성 검사이지 실제 선택한 파일이나 dataset과의 결합은 아니다.

Rust의 형태는 다음과 같다. application-specific `inspect` 함수 대신 report를 native caller가 처리한다.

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

TS batch array는 hole·accessor·추가 property 없는 dense own-data 배열이어야 한다. handle 복사/위조/잘못된 receiver는 인증에 실패하고 이미 소비한 handle은 재소비할 수 없다. Rust `into_report(self)`는 값을 소비한다. 두 결과 모두 filesystem permission이 아니라 unbound data다.

## 집계 의미

| 결과 | 반환 데이터 |
| --- | --- |
| `Write` | trial의 complete rows를 signed i64 tuple key 순서로 반환 |
| `Noop` | 원래 baseline의 순서와 중복까지 그대로 반환 |
| `Refused` | 원래 baseline, encounter 순서의 모든 stored/rejected 충돌 쌍, inserted=0 |

Baseline의 duplicate key는 마지막 owner를 유지하지만 replay는 incoming count에 넣지 않는다. Incoming Same과 반복 Clash가 state를 바꾸지 않더라도 별도 observation으로 센다. Refused도 complete unchanged count를 유지하며 provisional insert는 밖으로 나가지 않는다.

Counts는 checked u64이며 TS에서는 bigint다. TS group은 `{symbol,dayIndex:bigint}` 또는 `null`이다. 어떤 row/group/counter/control/close/consume 검사라도 실패하면 성공 report 없이 전체 private trial을 버린다.

**유한 controller가 임의 크기 map, batch, count 구현을 수학적으로 증명하는 것은 아니다.** collection runtime은 생성 코드와 native tests의 별도 계약이다. output receipt는 `storageAuthority:false`를 기록한다.

근거: [v6 guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/partition-fold.md), [composition](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-composition.ts), [family contract](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/partition-contract.ts), [TS fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-typescript.ts), [Rust fold generator](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/backends/partition-rust.ts), [TS tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-typescript.test.ts), [Rust tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/partition-rust.test.ts).
