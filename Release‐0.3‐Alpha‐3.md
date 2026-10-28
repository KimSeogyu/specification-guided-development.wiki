# SGD 0.3 alpha 3: 응답 호환성과 릴리즈 패키징

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903%E2%80%90English)

## 이번 릴리즈에서 바뀐 점

SGD `v0.3.0-alpha.3`는 빌드 요약 응답 형식을 바꾸고, 별도의 리소스 프로토콜 검증기를 제거하며, 격리된 릴리즈 패키징 워크플로를 추가한다. 도메인 생성에는 앞서 도입된 TypeScript·Rust 도메인 API를 계속 사용한다. 이번 릴리즈가 폐기된 Rust 분석기나 v5/v6 프로젝트 프로필을 복구하는 것은 아니다.

이 가이드의 기준은 공개 저장소 **1431237867**, 릴리즈 **426545041**이다. 공개 시각은 **2026-10-28 10:49:55 UTC**, 태그가 가리키는 커밋은 `5c86aa0f8776ba81e94e7031572d7b5f0be5c5df`이다. [릴리즈](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.3)와 [alpha.2 이후 변경](https://github.com/KimSeogyu/specification-guided-development/compare/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4...5c86aa0f8776ba81e94e7031572d7b5f0be5c5df)을 함께 볼 수 있다.

## 요약 응답을 읽는 코드부터 확인한다

`sgd_model`과 `sgd_build`의 기본 응답은 여전히 요약이다. 다만 스키마 식별자가 `sgd-build-summary-v1`에서 `sgd-build-summary-v2`로 바뀐다. 투영된 v1 모델의 검증 항목 이름도 `legacy-tlc`에서 `projected-tlc`로 바뀐다. 범위는 여전히 `observed-possible-transitions`이므로 이름이 바뀌었다고 검증 강도가 높아지는 것은 아니다.

런타임을 교체하기 전에 스키마와 검증 항목 이름을 정확히 비교하는 소비 코드를 수정한다. 모르는 응답 형식을 받았을 때 범위 정보를 버리고 성공으로 취급해서는 안 된다. 완전한 자동자 IR이 필요하면 `detail: "full"`을 요청하거나 `sgd_inspect`를 사용한다. CLI의 `model`·`build` 결과와 SDK의 `buildProject()`는 완전한 IR 응답을 유지하며, `buildProjectReport()`는 자동자와 요약을 함께 제공한다.

근거: [요약 스키마](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/src/build-report.ts), [컴파일러 검증 항목](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/src/compiler.ts), [MCP 도구](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/src/mcp.ts), [요약 테스트 소스](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/tests/build-report.test.ts).

## 리소스 라이브러리의 import를 점검한다

이번 릴리즈는 `src/resource-protocol.ts`와 해당 가이드, 별도 검증기 테스트를 제거한다. 제거된 모듈은 `validateResourceProtocol`, `validateResourceProtocolSource`, `validateObservedResourceProtocol`, `validateObservedResourceProtocolSource` 및 관련 바인딩 스키마·타입을 제공했다. 이를 import하는 애플리케이션은 이관 계획을 세우기 전까지 호환되는 SDK를 유지해야 한다. 일반 입력 lowering이 기존 검증기의 소스 조건과 관계 검사를 그대로 대체하지는 않는다.

혼합 입력 기능 자체가 사라진 것은 아니다. 라이브러리의 `lowerSymbolicModel`에 `profile: 'protocol'`을 지정하면 불투명 식별자와 유한 스칼라를 함께 쓰는 symbolic IR 버전 3을 만들 수 있다. 이름이 있는 입력 두 개 또는 세 개를 사용하며, 불투명 식별자와 유한 스칼라 입력이 각각 하나 이상 있어야 한다. 유한 도메인은 같은 스칼라 종류의 서로 다른 값 1–64개를 갖는다. 해석기는 텍스트가 같더라도 유한 값과 불투명 식별자를 구별한다. 이 경로는 라이브러리 프로필이지 **`sgd build`가 받는 프로젝트 형식이 아니다**. 실제 파일이나 리소스의 접근·변경 권한을 확보했다는 뜻도 아니다.

근거: [혼합 입력의 범위](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/product-inputs.md#mixed-opaque-and-finite-inputs), [남아 있는 백엔드 테스트 소스](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/tests/resource-outcome-backends.test.ts), [릴리즈 비교](https://github.com/KimSeogyu/specification-guided-development/compare/8f0a435896b11e74ef03c81a8ee4e9905d9d12a4...5c86aa0f8776ba81e94e7031572d7b5f0be5c5df). 이전 [소스와 리소스 가이드](https://github.com/KimSeogyu/specification-guided-development/wiki/Source%E2%80%90and%E2%80%90Resource%E2%80%90Profiles)는 당시 소스 기준을 유지한다.

## 피드 이름보다 실제 아카이브 버전을 확인한다

릴리즈는 호스트별 네이티브 플러그인 패키지와 SDK 아카이브를 제공한다. [네이티브 플러그인 가이드](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins)에 따라 사용할 호스트의 패키지를 선택하고, 이전 파일을 보존하며, 활성화 후 실제 런타임을 확인한다.

**alpha.3 태그에 고정된** 기본 Claude alpha `marketplace.json`은 아직 **alpha.2** 아카이브를 가리킨다. 별도의 `parangsae-marketplace.json`은 제거된다. 따라서 이 태그의 피드를 사용하면 alpha.3가 설치된다고 단정하거나, 피드 갱신이 애플리케이션 SDK까지 이관한다고 생각해서는 안 된다. 최신 브랜치의 피드는 태그 이후에 독립적으로 바뀔 수 있다. 선택된 아카이브와 실행 중인 버전을 따로 확인해야 하며, 릴리즈 공개만으로 기존 세션이 다시 로드되지는 않는다.

근거: [태그에 고정된 카탈로그](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/marketplaces/claude-code/alpha/darwin-arm64/marketplace.json), [플러그인 절차](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md).

## 패키징 검사와 검증 범위를 구분한다

새 패키징 워크플로는 별도의 macOS 실행기를 사용한다. 소스에 따르면 요청 버전과 소스 커밋을 확인하고 아카이브를 만든 뒤, 압축을 푼 플러그인의 파일 목록·내용·권한을 준비된 패키지와 비교한다. 추출된 런타임 버전도 확인하고, 아카이브 해시와 소스 식별 정보를 매니페스트에 기록한 후 초안 프리릴리즈를 만든다. 이는 패키지가 준비된 결과물과 대응하는지 확인하는 절차이지, 생성된 애플리케이션이나 외부 효과를 증명하는 절차는 아니다.

이번 문서 검토에서는 [워크플로 소스](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/.github/workflows/package-release.yml), 변경된 구현, 테스트 소스를 읽었다. 워크플로를 실행하거나 아카이브를 설치하지 않았으며 네이티브 테스트도 실행하지 않았다. 소스에 적힌 검사 절차와 실제 실행 결과는 구분해야 한다.

비동기 `Ports`, 페이로드를 소유하는 동기 `SyncPorts`, retained 변수의 경계는 [alpha.2 Rust 도메인 가이드](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)에서 계속 확인할 수 있다. Rust 1.92.0과 맞는 rustfmt는 직접 실행 가능한 도구나 rustup 도구 체인으로 제공할 수 있다. alpha.3는 이미 있던 이 선택 동작을 문서에서 명확히 한다. TLC는 설정된 유한 모델을, Lean은 유한 연산 프로토콜을 검사한다. 생성기, 아티팩트 검사기, 포매터, 네이티브 컴파일러, 외부 효과, 애플리케이션 통합은 별도의 신뢰 경계로 남는다. 참고용 증명이 제품 Rust 백엔드의 정확성을 검증하는 것은 아니다.

이번 가이드에는 새 모델 그림을 추가하지 않는다. 렌더러 변경은 투영 그래프에 대한 설명 문구 수정이며, 새로운 모델 동작을 추가하지 않는다. 기존 [모델 그림](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations)은 원래 소스와 도구 버전 기준을 유지한다. 정적 SVG와 탐색 가능한 HTML은 서로 다른 결과물이다.
