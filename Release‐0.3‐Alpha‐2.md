# SGD 0.3 alpha 2: Rust 도메인

[English](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902%E2%80%90English) · [홈](https://github.com/KimSeogyu/specification-guided-development/wiki/Home)

## 목적과 릴리즈 기준

SGD `v0.3.0-alpha.2`는 제한된 유한 TLA+ 모델에서 Rust 도메인을 생성한다. 비동기 효과 포트와 구체적인 payload를 추출할 때까지 보유하는 동기 소유자를 지원한다. 과거 Rust 분석기나 v5/v6 collector 프로필을 복원하는 변경은 아니다. 해당 기능을 사용하는 기존 애플리케이션은 SDK 버전을 별도로 고정한다.

이 페이지의 기준은 공개 저장소 **1431237867**, 릴리즈 **426467900**, 공개 시각 **2026-10-28 09:28:31 UTC**이다. 태그가 가리키는 커밋은 `8f0a435896b11e74ef03c81a8ee4e9905d9d12a4`이다. [릴리즈](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.2)와 [고정 소스 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/docs/domain-code.md#rust)를 함께 읽는다.

## 비공개 소유권과 허용된 연산

생성된 Rust 소유자는 machine과 포트를 비공개 필드에 보관한다. 호출자는 일반 `PublicEvent`와 이름이 정해진 연산 메서드를 사용하며, 공개 이벤트 변환으로 연산 시작이나 완료 이벤트를 만들 수 없다. 중앙 전이 가드는 모델이 허용하는 경로만 받아들인다. 검사 수를 늘리는 대신 상태를 직접 변경하거나 호출자가 완료 결과를 선택하는 접근 경로를 제거하는 구조이다.

비동기 연산은 소유자를 가변 대여한다. 포트를 호출하기 전에 시작 전이를 확정하고 실제 `Result`에 따라 성공 또는 실패 전이를 선택한다. 거절된 연산은 포트를 호출하지 않는다. `Completed`는 원래 결과를 보존하며 `CompletionRejected`는 내부 완료가 실패하더라도 관찰된 결과를 남긴다. snapshot은 machine을 바꾸는 핸들이 아니라 복사된 모델 상태를 제공한다. 구현은 [생성기](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/src/backends/domain-rust.ts)에 있다.

| API | 목적 |
| --- | --- |
| `Ports`와 비동기 도메인 | 소유자를 가변 대여한 동안 비동기 포트를 실행한다. |
| `SyncPorts`와 동기 도메인 | 생성 때부터 payload를 소유하고 동기 포트에 공유 참조를 대여한다. |
| `payload()` | payload를 추출하지 않고 대여한다. |
| `into_parts(self)` | 소유자를 소비하고 payload, 포트, 최종 snapshot을 추출한다. |

동기 포트에는 별도의 연산 입력과 포트 구현에 대한 가변 접근도 전달된다. 포트 구현은 한 번만 소비하는 writer를 보관할 수 있다. 정상적으로 반환하는 거절·성공·실패 경로에서 소유자는 payload를 유지한다. 연산 결과에는 실제 결과와 snapshot이 담긴다.

## 모델의 보유 상태를 연결하고 빌드하기

`binding.domain`이 있는 v2 finite-owned 프로젝트에서 `targets`를 `["rust"]` 또는 `["typescript", "rust"]`로 설정한다. 이 Rust 대상은 별도의 retained 프로필이나 symbolic 프로필을 지원하지 않는다. 프로젝트 파일 옆에 모델과 설정 파일을 유지하고 기존 TLC/Lean 빌드를 실행한다. 생성되는 Rust 2021 crate는 의존성이 없으며 다음 명령으로 빌드한다.

```sh
cargo build --manifest-path generated/rust/Cargo.toml
```

Rust 생성과 최신성 검사에는 Rust **1.92.0**과 같은 도구 체인의 rustfmt가 필요하다. formatter는 버전이 맞는 직접 실행 도구 또는 설치된 고정 rustup 도구 체인을 선택하며 기본 도구 체인을 변경하지 않는다. Node.js 22 이상, Java 17 이상, 고정 TLC와 Lean **4.35.0**도 필요하다. [도구 선택 구현](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/src/rust-format.ts)과 [플러그인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins)를 참고한다.

살아 있는 동기 소유자의 payload 보유 상태를 모델에 연결하려면 `binding` 안에 다음 필드를 추가한다.

```json
"rust": { "retainedVariable": "resident" }
```

지정한 변수는 Boolean이며 도달 가능한 모든 그래프 상태에서 참이어야 한다. 다른 종류나 거짓 값은 빌드가 거절한다. 이 바인딩을 사용하면 payload를 보유하지 않는 비동기 소유자를 Rust 공개 API에서 제외하므로 호출자가 그 생성 경로를 선택할 수 없다. 이 계약은 살아 있는 Rust 소유자 하나의 보유 상태를 설명하며 payload 내용이나 애플리케이션 전체 소유권을 증명하지 않는다. TypeScript도 함께 생성하더라도 그 소유자에 Rust payload 바인딩이 적용되지는 않는다.

## 근거와 범위

TLC는 설정된 유한 모델을 검사하고 Lean은 숫자로 표현한 전이 그래프와 retained-owner 참조 프로토콜을 검사한다. [Lean 모듈](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/proofs/domain/RetainedProtocol.lean)은 순수 callback과 수학적 추출을 모델링하며 native Rust의 선형 소비를 증명하지 않는다. [artifact 검사기](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/src/rust-domain-artifact.ts)는 생성 구조를 그래프·바인딩 및 고정된 포맷의 소스 형태와 대조한다. 이 검사는 비공개 소유권 구조를 보완하며 생성기·검사기·formatter·Rust 컴파일러·native 구현 자체의 형식 증명은 아니다.

[Rust 도메인 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/tests/rust-domain.test.ts), [artifact 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/tests/rust-domain-artifact.test.ts), [보유 프로토콜 테스트](https://github.com/KimSeogyu/specification-guided-development/blob/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4/tests/retained-domain-proof.test.ts)는 성공·실패·거절, payload 보유, future 중단, 허용되지 않는 facade import와 변조된 생성 artifact를 다룬다. 이번 Wiki 작업은 이 소스를 읽었으며 native Rust 테스트를 실행하거나 릴리즈 archive를 설치하지 않았다.

시작된 비동기 future를 버리거나 panic이 발생하면 소유자가 대기 상태에 남을 수 있다. 이 프로필은 취소 복구, 영속성, 장애 복구, 효과의 원자성 또는 최종 완료를 제공하지 않는다. 공유 payload 참조에도 내부 가변성 필드가 있을 수 있다. panic, abort, 호출자의 drop, unsafe 코드와 외부 효과는 정상 반환 시 보유 계약의 범위 밖이다. 유한 모델 근거나 API 제약만으로 경제적 타당성 또는 모든 버그의 불가능성을 주장하지 않는다.

## 기존 그림과 이관

alpha.1과 alpha.2 사이에 기존 그림의 TLA+ 모델이나 Pele renderer는 변경되지 않았다. [Pele 그림](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations)은 원래 모델·도구 버전 고정을 유지하며 이번 Rust payload 계약을 나타내는 그림이 아니다. 새로 생성한 그림으로 표시하지 않는다. 정적 SVG는 대화형 HTML의 탐색 기능을 제공하지 않으며 Pele와 Graphviz는 서로 다른 renderer이다.

[alpha.1 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%901)는 당시 릴리즈의 기록으로 보존한다. 새 Rust 도메인은 제거된 SDK 프로필의 자동 이관 경로가 아니다. 릴리즈 공개만으로 애플리케이션의 의존성 고정이나 실행 중인 플러그인 세션도 바뀌지 않는다.
