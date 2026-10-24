# Specification Guided Development 기술 문서

Specification Guided Development(SGD)는 **TLA+의 규칙을 TypeScript와 Rust의 생성된 상태 소유자와 소스 검사로 연결하는 도구**다. 명세에 맞는 선언을 더 많이 붙이는 것보다, 애플리케이션이 보호된 상태를 직접 만들거나 바꾸지 못하고 허용된 API를 통해서만 전이하도록 만드는 것이 실행 프로필의 핵심이다.

다만 현재 구현이 모든 잘못된 애플리케이션 경로를 없앤 것은 아니다. 생성된 live object와 닫힌 데이터 fold의 경계는 구현되어 있지만, 실제 파일 로딩·writer·재시작·전체 소스 경로의 권한까지 닫는 작업은 남아 있다. 해시와 freshness 검사는 이 경계를 유지하는 보조 증거이며, 그 자체가 상태 소유권이나 저장 권한은 아니다.

## 읽는 순서

| 목적 | 문서 |
| --- | --- |
| 10분 안에 모델에서 실행 API까지 확인 | [빠른 시작](Quickstart) |
| 왜 이런 구조인지, 컴파일러가 어디서 무엇을 검사하는지 | [설계와 아키텍처](Design-and-Architecture) |
| 사용할 버전과 JSON 설정 선택 | [프로젝트 스키마](Project-Schema) |
| TypeScript와 Rust 소유자 사용 | [생성 API](Generated-APIs) |
| 실제 Fact와 여러 행을 다루는 방법 | [행과 파티션 소유권](Row-and-Partition-Ownership) |
| Rust 소스 분석, codec, 추상 resource 지원 | [소스와 리소스 프로필](Source-and-Resource-Profiles) |
| 변경·테스트·CI 절차 | [검증과 개발](Verification-and-Development) |
| 생성물 관리와 실패 진단 | [출력과 문제 해결](Output-and-Troubleshooting) |
| 구현된 보장과 아직 없는 보장 | [한계와 로드맵](Roadmap-and-Guarantees) |

## 현재 지원 범위

| 프로젝트 | 역할 | 핵심 입력 | 생성 결과 |
| --- | --- | --- | --- |
| v1 | 전이 선언·모듈 의존성 진단 | 한 문자열 변수로 투영한 TLC 그래프 | TS/Rust checker |
| v2 `finite-owned` | 전체 유한 상태 소유 | 모든 지원 scalar 변수의 concrete state | private 상태와 `read`/`send` |
| v3 `symbolic-owned` | 한 opaque 데이터 입력 | SANY equality/copy 관계 | 실제 입력으로 action을 선택하는 소유자 |
| v4 `symbolic-owned` | 독립 payload/provenance 입력 | 서로 다른 nominal domain 2–3개 | 고정 인자 API와 complete state |
| v5 `row-owned` | 실제 Rust Fact 전체 행 | audited Eq, getter, metadata와 v4 관계 | sealed Rust 행 소유자 / 인증된 TS DTO |
| v6 `partition-fold` | 닫힌 컬렉션 fold | v5 행 + v2 제어 + literal family metadata | 한 번 소비하는 **unbound** report |

별도 library/helper API로 mixed opaque/finite input, 추상 resource protocol, closed Rust source scope, native codec recipe가 있다. 이를 새 프로젝트 버전이나 완성된 storage API로 해석하면 안 된다.

## 기준과 버전

이 Wiki는 `main`의 **`67514ec9be6ac1279f6060c5c33dc74f54557923`**, 2026-10-24 기준이다. 모든 소스 링크를 이 SHA에 고정했다. 프로젝트 JSON 버전(v1–v6), symbolic IR 버전(v1–v3), npm/플러그인 버전(`0.2.0-alpha.1`)은 서로 다른 번호다.

`v0.2.0-alpha.1` 공개 macOS arm64 패키지와 현재 소스도 같지 않다. 이후 병합된 [#19](https://github.com/KimSeogyu/specification-guided-development/pull/19)의 stale-output 상세 진단과 [#20](https://github.com/KimSeogyu/specification-guided-development/pull/20)의 자동 Fit은 이 소스 기준에 포함되지만 기존 release archive를 바꾸지 않는다.

근거: [README](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/README.md), [프로덕션 목표](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/production-goal.md), [컴파일러 진입점](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/compiler.ts), [패키지 버전과 스크립트](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/package.json).
