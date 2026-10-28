# 출력과 문제 해결

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting-English)

**alpha.3 호환성:** 현재 릴리즈는 `sgd-build-summary-v2`와 `projected-tlc`를 사용하고, `src/resource-protocol.ts`와 전용 검증기 테스트를 제거했다. 아래 예제는 과거 소스 기준을 유지한다. [alpha.3 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903)를 확인하고 이전 API나 요약 형식을 현재 계약으로 사용하지 않는다.

**과거 버전 가이드:** 이 페이지는 고정된 0.3 이전 예제를 보존하며 현재 지원표가 아니다. 이전 Rust 생성기·분석기와 v5/v6 프로필은 여전히 폐기된 상태이다. 0.3.0-alpha.2는 별도의 Rust 도메인 대상을 추가하며 이전 API를 복원하지 않는다. 아래 예제에는 이전 SDK를 유지하고 새 대상에는 [현재 Rust 도메인 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 따른다.

**Alpha.4 추가 기능:** 이 문서는 기존에 고정한 소스 기준을 유지한다. 새 v2 연산 binding, 통제된 계약 비교, MCP 응답 변경과 artifact 준비 경로는 [payload 보존 연산과 계약 비교](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)에서 확인한다.

## CLI와 MCP

SGD는 같은 컴파일러 기능을 CLI와 MCP로 제공한다. Source checkout에서는 `node dist/cli.js`를, 설치된 CLI에서는 `sgd`를 진입점으로 사용한다.

| 명령 | 필수 인자 | 의미 |
| --- | --- | --- |
| `build` | `--project --jar --out` | v1–v6 검증 후 진단/authority 생성, 선택 `--check` |
| `model` | `--project --jar --out` | v1–v5 model-only; v6는 거절 |
| `compile` | `--project --dot --out` | v1 imported DOT만, 선택 `--check` |
| `inspect` | `--ir` | typed IR 읽기 |
| `visualize` | `--ir` 1회 이상, `--out` | offline Pele 출력 |
| `refine` | `--abstract --concrete --binding --out` | supplied symbolic IR erasure, 선택 `--check` |
| `mcp` | 없음 | stdio server |

MCP는 `sgd_model`, `sgd_build`, `sgd_compile`, `sgd_inspect`, `sgd_visualize`, `sgd_refine`을 노출한다. Server가 cache에서 실행될 수 있으므로 경로는 absolute path로 전달하고, `sgd_visualize.ir`에는 경로 배열을 넣는다.

Refine의 결과 처리 방식은 인터페이스마다 다르다. **MCP `sgd_refine`은 `out/check` 없이 read-only 결과를 반환하고**, CLI refine은 managed `refinement.json`을 기록한다.

`model`은 모델을 살펴볼 IR을 생성하는 명령이다. V3–v5에서 executable authority까지 만들려면 orbit, input oracle, Rust row binding을 포함하는 `build`를 사용한다. V6는 참조한 row/control project를 각각 `model`로 확인한다. Imported DOT를 받는 `compile --dot`는 v1 진단용이며, v2–v6 요청에는 `TLC206`을 반환한다.

## 주요 생성물

| 파일 | 읽는 목적 |
| --- | --- |
| `automaton.json` | projected / exact finite / configured symbolic witness의 구분 |
| `binding.json` | 선택한 code correspondence |
| `verification.json` | source/config/tool 및 생성 scope |
| `model.dot`, `tlc.log` | finite run의 graph와 실행 로그 |
| `semantic.xml`, `symbolic-model.json` | SANY 의미 정보와 lowered relation |
| `orbit-proof.json` | equality/copy orbit와 accepted/disabled cases |
| `input-verification.json`, `input-oracle.dot` | 원래 action의 finite input 대조 |
| `row-binding-plan.json` | Eq·codec·모든 native field와 source inventory |
| `partition-plan.json`, `models/row`, `models/control` | v6 composition과 두 모델의 evidence |
| `typescript/`, `rust/` | 선택 profile의 checker 또는 owner |
| `.sgd-generated.json` | compiler가 소유하는 output inventory |

생성하는 파일의 조합은 선택한 profile에 따라 달라진다. Visualization은 `index.html`, `structure.svg`, `structure.mmd`, `models.json`을 별도로 만든다. source output과 view output을 나눠 두면 재생성과 문서용 렌더링을 독립적으로 관리할 수 있다.

## 안전한 재생성

최초 생성에는 empty directory를 사용한다. 이후에는 `.sgd-generated.json`이 소유 파일을 관리하며, 컴파일러는 이 inventory 밖의 기존 파일과 nonempty unmanaged directory를 보호한다. 재생성은 owned file을 갱신하고 제거한 target이나 model-only 전환으로 불필요해진 checker를 정리한다. 애플리케이션 검사 파일은 이 output inventory와 별도로 checker에 전달한다.

`--check`는 generated source의 exact bytes와 stable artifact/receipt field를 비교한다. 비교 대상에서 TLC log와 execution receipt의 실행별 변동 필드는 제외한다. 따라서 source bytes가 그대로여도 다른 stable evidence가 달라지면 변경으로 보고한다.

## TLC104 상세 진단

현재 main에는 [#19](https://github.com/KimSeogyu/specification-guided-development/pull/19)의 `sgd-stale-output-v1` 진단이 있다. 기존 alpha archive는 업그레이드 전까지 이전 동작을 유지한다.

| 필드 | 내용 |
| --- | --- |
| `differences` | inventory 추가/삭제, missing/content, stable receipt 변경, invalid receipt |
| `sourceInventories` | 알려진 row plan/receipt에 기록된 application path 또는 model module의 변화 |
| `generatedSources` | `unchanged`, `changed`, `incomplete`, `not-generated` 상태와 개별 file 목록 |
| `nextAction` | 차이를 검토하고 명시적으로 일반 generation을 다시 실행 |

CLI는 JSON error와 optional `diagnostic`를 stderr에 쓰고 exit 2로 종료한다. MCP는 JSON text error 및 `isError:true`를 유지한다. Library에서는 `dist/compiler.js`가 export하는 `StaleOutputError`와 `StaleOutputDiagnosticSchema`를 사용할 수 있다.

과거 receipt가 없거나 유효하지 않으면 `previous-unavailable`로 표시한다. Diagnostic은 알려진 artifact에 기록된 path를 label로 비교하며, 해당 경로의 파일을 다시 열지 않는다.

변경을 반영할 때는 모든 artifact 차이를 검토한 뒤 일반 generation을 실행한다. 이 절차가 source·binding·receipt의 일치를 유지한다. `--check`는 기존 output을 보존하므로 결과를 검토하는 동안에도 이전 생성물을 확인할 수 있다.

## 중단된 생성 복구

`.sgd-output.lock`의 exclusive lease와 `.sgd-transaction.json`의 before/after bytes로 cooperating generator의 중단을 다룬다. Linux/macOS에서 같은 host/boot/PID namespace와 process start identity로 이전 owner가 실제 inactive임을 확인한 뒤 일반 generation이 복구할 수 있다.

복구는 일반 generation에서 수행하며, `--check`는 미완료 transaction을 보고하는 데 사용한다. Lock을 처리할 때는 경과 시간이 아니라 owner의 process identity를 확인한다. Edit된 bytes, symlink, unrelated file, 불명확한 process identity, 다른 host/boot, 지원 밖 platform은 수동 검토 대상으로 남긴다. 상태를 확인하기 어려우면 기존 자료를 보존하고 별도 output directory에서 작업한다.

복구 범위는 trusted local filesystem에서 cooperating generator가 종료된 경우다. 파일은 개별적으로 publish하므로 전체 output의 atomic snapshot, 전원 장애 durability, application data recovery는 별도 설계가 필요하다.

## 자주 만나는 실패

| 증상 | 확인할 것 |
| --- | --- |
| `TLC001` | v1 선언 triple이 허용 edge에 있는가 |
| `TLC002` | 검사 construct·syntax·resolution이 지원되는가 |
| `TLC003` | direct internal dependency edge가 모델에 있는가 |
| `TLC104` | source/artifact/receipt 차이 또는 incomplete output transaction |
| `TLC206` | imported DOT로 executable authority를 요청하지 않았는가 |
| `TLC305` | row schema/Eq/field/metadata/representation 경계; legacy outcomes 제거 |
| `TLC306` | v6 reference·composition 또는 model-only 제한 |
| `TLC308` | closed source-scope의 unsupported target/body/effect |
| `TLC309` | codec mapping·constructor·captured input closure |

Generated v1 checker는 0(pass), 1(violation), 2(invalid input/source syntax)로 결과를 구분한다. Compiler CLI의 오류는 exit 2로 반환한다. Native TS API가 종료하면서 `context canceled`를 출력할 수 있으므로 최종 결과는 JSON diagnostics와 exit status로 확인한다. Parser가 없으면 generated `typescript/package.json`에 선언한 dependencies를 설치한다.

근거: [CLI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/cli.ts), [MCP](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/mcp.ts), [managed output](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/managed-output.ts), [stale 진단](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/output-check.ts), [복구 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/managed-output.md), [output tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-check.test.ts), [recovery tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-recovery.test.ts).
