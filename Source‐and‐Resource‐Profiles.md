# 소스와 리소스 프로필

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles-English)

**alpha.3 호환성:** 현재 릴리즈는 `sgd-build-summary-v2`와 `projected-tlc`를 사용하고, `src/resource-protocol.ts`와 전용 검증기 테스트를 제거했다. 아래 예제는 과거 소스 기준을 유지한다. [alpha.3 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903)를 확인하고 이전 API나 요약 형식을 현재 계약으로 사용하지 않는다.

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

SGD는 행 표현, 프로젝트 소스, codec, resource protocol을 서로 다른 분석 단위로 다룬다. 이 문서는 v5의 whole-row 분석 범위와 CLI project v1–v6에 별도로 제공되는 library/helper API를 설명한다. 각 결과의 profile과 scope를 기준으로 필요한 증거를 조합하고, 실제 저장 권한으로 연결해야 할 작업은 로드맵에서 확인할 수 있다.

## Rust whole-row 분석의 범위

v5 analyzer는 `syn` AST를 사용해 production library module, local path dependency, import/re-export를 추적한다. 이 과정에서 지원되는 Eq conjunction, finite u32 quotient, owned primitive field, unit enum, one-field wrapper와 exact getter를 분석한다. Timestamp macro는 제한된 template을 검증하고 expansion AST까지 읽어 실제 표현을 확인한다.

이 profile은 필드의 분류와 불변성을 확인할 수 있는 소스를 대상으로 한다. 지원하지 않는 Eq, 미분류 field, shared mutable 값, custom Clone/Drop, shadowed trait·primitive·macro, 조건부 bound item, opaque implementation-producing macro는 거절한다. Getter chain은 최대 4개이며 값을 소비하는 getter에는 derived Copy가 필요하다. Production-library 분석에서는 literal test/Kani 조건을 제외하며, 애플리케이션의 전체 target·feature·effect coverage는 별도 통합 요구사항으로 남는다.

재생성 때 이전 출력이 자기 자신의 입력으로 들어가지 않도록, compiler가 관리하는 adapter·primitive library·manifest의 정확한 경로만 source 분석에서 제외한다. 원래 module hook, manifest, local Cargo config는 계속 분석하며, bound type이 제외된 generated file에서 해석되면 거절한다. 경로 단위의 제한된 제외로 staleness 순환을 피하면서 나머지 소스 검사는 유지하는 방식이다.

## Closed source scope

```sh
cargo build --locked --release --manifest-path tools/rust-bindings/Cargo.toml
tools/rust-bindings/target/release/sgd-rust-bindings source-scope --root /absolute/app
```

`source-scope`는 `cargo metadata --offline --locked`로 발견한 library, binary, integration test, example, bench target을 작은 unconditional Rust 언어로 검사한다. 함수 re-export와 immutable alias를 실제 identity까지 해석하므로, 로컬 함수 이름 `write`는 허용하면서 `std::fs::write`로 이어지는 경로는 거절할 수 있다. 읽은 모든 함수 body와 import가 검사 대상이며 사용하지 않는 함수도 포함된다. `CARGO_TARGET_DIR`를 별도로 설정했다면 위 executable 경로를 그에 맞게 바꾼다.

초기 profile의 검사 범위를 유지하기 위해 registry dependency, feature/conditional view, build script, procedural macro, custom type·trait·receiver dispatch, callback, closure, mutable binding, unsafe를 거절한다. Documentation attribute와 comment도 제외하는데, doc test가 Cargo metadata에 없는 executable을 만들 수 있기 때문이다. 현재 Parangsae 전체 소스를 분석하려면 이 작은 언어 밖의 표현을 다룰 추가 profile이 필요하다.

성공 결과는 `rust-source-scope-v1`, scope `all-discovered-targets-unconditional-closed-source`, `storageAuthority:false`를 기록한다. 반환 전에는 target 발견 결과, source bytes, absence probe를 다시 확인하며, 실패 시 `TLC308` 진단을 낸다. 이 재확인 절차와 atomic filesystem snapshot의 차이는 로드맵의 환경 경계에 정리한다.

## Native codec recipe

`rust-codec-recipe-v1`은 v5의 getter 분석을 확장해 decode constructor의 실제 동작까지 확인한다. Selected Fact, codec module, encoder/decoder leaf, plain wire type, literal physical-column descriptor를 하나의 분석 단위로 묶고, 모든 column·native field·wire field가 각각 한 번씩 대응하는지 검사한다.

```sh
cargo run --locked --manifest-path tools/rust-bindings/Cargo.toml -- codec-recipe \
  --root tests/fixtures/rust-codec-recipe/parangsae \
  --binding tests/fixtures/rust-codec-recipe/codec-binding.json
```

Constructor 검사는 실제로 해석된 type, signature, body를 기준으로 한다. 현재 recipe는 exact scalar identity, one-field tuple wrapping, 현재 ASCII Symbol validation 알고리즘을 지원한다. `new`라는 이름만으로 허용 여부를 결정하지 않으며, 지원 범위를 벗어난 constructor·dispatch·conditional item·callback·추가 helper body는 거절한다.

Funding fixture는 Eq가 제외하는 최초 수신 시각을 포함해 9개 physical field를 보존한다. Encoder와 decoder가 같은 실수를 하더라도 round trip에 숨지 않도록 physical field를 독립적으로 비교하는 테스트를 둔다. Descriptor와 양쪽 leaf를 함께 변경하면 다른 source format을 정의할 수 있으므로, 실제 기존 Parquet 파일과의 호환성도 통합 과정에서 확인해야 한다.

| 경로 | API |
| --- | --- |
| Rust library | `analyze_codec_recipe(root, binding_path)` → `CheckedCodecRecipe`; `report()`, `recheck()` |
| TypeScript library | `analyzeCodecRecipe({application,binding})`; `recheckCodecRecipe({report})` |
| helper CLI | `codec-recipe --root APP --binding JSON` |

TypeScript의 recheck는 최초 분석이 반환한 report object에 연결된 private context를 사용한다. 따라서 다시 검사할 때는 같은 객체를 보관해 전달해야 하며, JSON serialize/parse나 복사본으로 live capture를 복원할 수는 없다. Recipe report는 scope `selected-codec-and-native-constructor-closure`, `storageAuthority:false`를 기록하고 오류에는 `TLC309`를 사용한다.

Cargo discovery는 `discovered-targets-only` inventory를 제공하고, 선택한 codec과 constructor의 body 검사는 별도로 수행한다. Default-registry prerequisite와 global config·cache·toolchain·platform은 명시된 trusted environment에 속한다. 새 captured-input 경로는 기존 generated exclusion을 재사용하지 않으므로, resource output의 bootstrap과 재생성을 연결하려면 controlled expected-source 경계가 추가로 필요하다.

근거: [Rust helper reference](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tools/rust-bindings/README.md), [codec guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codec-recipes.md), [codec TS API](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/codec-recipe.ts), [fixture binding](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/codec-binding.json), [codec tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/codec-recipe.test.ts).

## Mixed inputs와 추상 resource protocol

Library의 `lowerSymbolicModel({... ,profile:'protocol'})`은 opaque identity와 finite scalar input을 함께 표현하는 symbolic IR v3를 만든다. Finite domain은 한 scalar kind의 값 1–64개로 구성된다. 이 입력은 native TypeScript에서 string/Boolean/bigint literal union으로, Rust에서는 각 finite input 위치의 enum으로 생성된다.

이 경로의 추상 소유자는 `send(resource,event)`로 전달받은 관찰에 따라 모델 상태를 전이한다. 예를 들어 `present`는 호출자가 제공한 추상 입력이므로, 실제 파일을 연 결과로 인증하려면 native resource 소유자가 그 관찰을 내부에서 생산하도록 연결해야 한다.

- v1 binding: `validateResourceProtocol` / `validateResourceProtocolSource`
- v2 observed outcome binding: `validateObservedResourceProtocol` / `validateObservedResourceProtocolSource`
- coverage는 `required-before-write` 또는 `independent`

`validateResourceProtocol`과 `validateObservedResourceProtocol`은 필요한 source predicate와 전체 reachable relation을 함께 검사한다. 이름이 `Source`로 끝나는 함수는 predicate 검사만 수행하고 relation evidence를 반환하지 않는다. Binding은 변수 역할을 대응시키는 데이터이며 writer callback·source allowlist·임의 action table은 받지 않는다. Controlled SANY/TLC와 original-action oracle을 먼저 실행해 source evidence를 확보한 뒤 이 validator를 적용하는 순서다.

## Write 결과와 실패 관찰

Observed Write v2는 다음 네 terminal 관찰을 구분한다.

| 결과 | phase | writeOutcome | 확인된 replacement 수 |
| --- | --- | --- | --- |
| 성공 | Done | Replaced | 1 |
| replacement 호출 전 실패 | Failed | NotReplaced | 0 |
| 호출 후 결과 불명 | Failed | Indeterminate | 0 |
| replacement 확인 후 후속 실패 | Failed | Replaced | 1 |

`Indeterminate`의 0은 **확인된 replacement가 0개**라는 기록이다. 호출 결과가 불명확하므로 파일이 그대로라고 판단하거나 안전한 재시도를 가정해서는 안 된다. `Replaced`는 replacement 성공 관찰을 보존하며, power-loss durability는 별도 계약으로 다룬다. Native resource 소유자로 연결할 때는 선택한 operation에서 이 관찰을 직접 생성하고, effect 전에 실패 가능한 transition과 count를 준비해야 한다.

두 validator의 현재 결과는 `storageAuthority:false`인 추상 evidence다. Library API로 제공되며 기존 project schema와 `sgd` build/MCP 인터페이스는 그대로 유지된다. Selected File 소유자, 실제 writer와 crash recovery는 로드맵에 남은 open/decode·baseline·coverage·sink 통합 작업에 속한다.

근거: [resource protocol 구현](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/resource-protocol.ts), [resource guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/resource-protocol.md), [source/law tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-protocol-laws.test.ts), [outcome tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcomes.test.ts), [native trace tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcome-backends.test.ts).
