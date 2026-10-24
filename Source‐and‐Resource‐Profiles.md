# 소스와 리소스 프로필

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles-English)

이 문서는 CLI project v1–v6 바깥의 별도 지원과 그 경계를 설명한다. **소스 분석 보고서, 추상 protocol 검사, 실제 storage authority는 같은 결과가 아니다.**

## Rust whole-row 분석의 범위

v5 analyzer는 `syn` AST로 production library module, local path dependency, import/re-export를 따라간다. 지원 Eq conjunction, finite u32 quotient, owned primitive field, unit enum, one-field wrapper와 exact getter를 분석한다. timestamp macro는 이름을 신뢰하는 대신 제한된 template을 검증하고 expansion AST를 분석한다.

지원하지 않는 Eq, 미분류 field, shared mutable 값, custom Clone/Drop, shadowed trait/primitive/macro, 조건부 bound item, opaque implementation-producing macro 등을 거절한다. Getter chain은 최대 4개이며 consuming getter에는 derived Copy가 필요하다. Production-library scope에서 literal test/Kani 조건은 제외된다. 이것은 all-target/all-feature/effect coverage가 아니다.

Controlled generated output 제외는 adapter/primitive library/manifest의 정확한 경로에만 적용한다. 원래 module hook, manifest, local Cargo config는 계속 source input이며 bound type이 제외된 generated file에서 나오면 거절한다. 예전 생성물이 자기 자신을 입력으로 삼아 무한 staleness를 일으키는 것을 피하는 장치이지 directory 전체 신뢰는 아니다.

## Closed source scope

```sh
cargo build --locked --release --manifest-path tools/rust-bindings/Cargo.toml
tools/rust-bindings/target/release/sgd-rust-bindings source-scope --root /absolute/app
```

`CARGO_TARGET_DIR`를 별도로 썼다면 실행 경로도 달라진다. 이 별도 command는 `cargo metadata --offline --locked`로 발견한 library, binary, integration test, example, bench target을 작은 unconditional Rust 언어로 검사한다. 함수 re-export와 immutable alias를 실제 identity로 해석하므로 `write`라는 이름 자체가 금지인 것은 아니고 `std::fs::write`로 해석되는 경로가 거절된다. 읽은 모든 함수 body와 import를 검사하며 unused 함수도 제외하지 않는다.

초기 profile은 registry dependency, feature/conditional view, build script, procedural macro, custom type/trait/receiver dispatch, callback, closure, mutable binding, unsafe, doc attribute/comment 등을 거절한다. doc test는 Cargo metadata에 열거되지 않는 executable을 만들 수 있기 때문이다. 현재 Parangsae 전체 source를 허용하는 일반 Rust verifier가 아니다.

결과는 `rust-source-scope-v1`, scope는 `all-discovered-targets-unconditional-closed-source`, `storageAuthority:false`다. 성공 전에 발견·source bytes·absence probe를 다시 확인하지만 atomic filesystem snapshot은 아니다. 실패 진단은 `TLC308`이다.

## Native codec recipe

v5 getter-only source plan만으로 decode constructor의 실제 동작을 알 수는 없다. `rust-codec-recipe-v1`은 selected Fact, codec module, encoder/decoder leaf, plain wire type, literal physical-column descriptor를 묶는다. 전체 column/native/wire field가 각각 한 번씩 대응해야 한다.

```sh
cargo run --locked --manifest-path tools/rust-bindings/Cargo.toml -- codec-recipe \
  --root tests/fixtures/rust-codec-recipe/parangsae \
  --binding tests/fixtures/rust-codec-recipe/codec-binding.json
```

선택한 native constructor의 실제 resolved type/signature/body를 검사한다. 현재 지원 recipe에는 exact scalar identity, one-field tuple wrapping, 현재 ASCII Symbol validation 알고리즘이 있다. 함수 이름이 `new`라는 이유로 허용하지 않는다. 지원 밖의 constructor, dispatch, conditional item, callback, 추가 helper body는 거절한다.

Funding fixture는 Eq에 없는 original receipt를 포함한 9개 physical field를 유지한다. Round trip만으로 paired encoder/decoder 오류가 숨지 않도록 physical field를 독립적으로 비교하는 test도 있다. 그러나 descriptor와 두 leaf가 함께 바뀌면 다른 source format을 기술할 수 있으므로 실제 기존 Parquet 파일의 compatibility는 별도 통합 의무다.

| 경로 | API |
| --- | --- |
| Rust library | `analyze_codec_recipe(root, binding_path)` → `CheckedCodecRecipe`; `report()`, `recheck()` |
| TypeScript library | `analyzeCodecRecipe({application,binding})`; `recheckCodecRecipe({report})` |
| helper CLI | `codec-recipe --root APP --binding JSON` |

TS recheck는 분석 때 만들어진 정확한 report object의 private context를 필요로 한다. JSON serialize/parse나 복사로 live capture를 복원할 수 없다. recipe report scope는 `selected-codec-and-native-constructor-closure`, storage authority는 false, 오류는 `TLC309`다.

Cargo discovery의 `discovered-targets-only`는 inventory 증거일 뿐 모든 target body/effect가 허용되었다는 뜻이 아니다. default-registry prerequisite, global config/cache/toolchain/platform은 명시된 trusted environment에 속한다. 새 captured route는 기존 generated exclusion을 재사용하지 않으며 resource output bootstrap/regeneration에 필요한 controlled expected-source 경계는 아직 남아 있다.

근거: [Rust helper reference](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tools/rust-bindings/README.md), [codec guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/codec-recipes.md), [codec TS API](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/codec-recipe.ts), [fixture binding](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/fixtures/rust-codec-recipe/codec-binding.json), [codec tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/codec-recipe.test.ts).

## Mixed inputs와 추상 resource protocol

Library `lowerSymbolicModel({... ,profile:'protocol'})`은 opaque identity와 finite scalar input을 함께 다루는 symbolic IR v3를 만든다. finite domain은 한 scalar kind의 1–64개 값이다. native TS는 string/Boolean/bigint literal union을, Rust는 각 finite input 위치의 enum을 생성한다.

이 경로로 만든 **추상 owner**는 `send(resource,event)`를 받아도 실제 파일을 열거나 writer 결과를 인증하지 않는다. 호출자가 `present`라고 말했다는 사실은 파일 로딩 증거가 아니다.

- v1 binding: `validateResourceProtocol` / `validateResourceProtocolSource`
- v2 observed outcome binding: `validateObservedResourceProtocol` / `validateObservedResourceProtocolSource`
- coverage는 `required-before-write` 또는 `independent`

`validateResourceProtocol`과 `validateObservedResourceProtocol`은 required source predicate와 complete reachable relation을 함께 확인한다. 이름이 `Source`로 끝나는 두 함수는 source predicate 검사만 수행하며 relation evidence를 반환하지 않는다. 변수 역할 매핑에 writer callback, source allowlist, 임의 action table을 넣지 않는다. 어느 함수도 TLC를 직접 실행하지 않으므로 controlled source/oracle evidence는 별도다.

## 실패 후 파일 상태를 과장하지 않기

Observed Write v2는 다음 네 terminal 관찰을 구분한다.

| 결과 | phase | writeOutcome | 확인된 replacement 수 |
| --- | --- | --- | --- |
| 성공 | Done | Replaced | 1 |
| replacement 호출 전 실패 | Failed | NotReplaced | 0 |
| 호출 후 결과 불명 | Failed | Indeterminate | 0 |
| replacement 확인 후 후속 실패 | Failed | Replaced | 1 |

`Indeterminate`의 0은 **확인된 replacement가 0개**라는 뜻이지 파일이 그대로라는 뜻이 아니다. `Replaced`도 durability를 뜻하지 않는다. 실제 native owner가 선택한 operation에서 이 관찰을 내부적으로 생산하고, effect 전에 실패 가능한 transition/count를 준비해야 storage 경계로 이어질 수 있다.

현재 두 validator 결과는 모두 `storageAuthority:false`다. 새 project schema, `sgd` resource build 명령, 새 MCP tool, selected File owner, writer, crash recovery를 제공하지 않는다. 다음 단위는 실제 open/decode·baseline·writer·coverage·sink closure와의 결합이다.

근거: [resource protocol 구현](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/resource-protocol.ts), [resource guide](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/resource-protocol.md), [source/law tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-protocol-laws.test.ts), [outcome tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcomes.test.ts), [native trace tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/resource-outcome-backends.test.ts).
