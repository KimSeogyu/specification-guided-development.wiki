# 출력과 문제 해결

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Output%E2%80%90and%E2%80%90Troubleshooting-English)

## CLI와 MCP

Source checkout은 `node dist/cli.js`, 설치된 CLI는 `sgd`를 사용한다.

| 명령 | 필수 인자 | 의미 |
| --- | --- | --- |
| `build` | `--project --jar --out` | v1–v6 검증 후 진단/authority 생성, 선택 `--check` |
| `model` | `--project --jar --out` | v1–v5 model-only; v6는 거절 |
| `compile` | `--project --dot --out` | v1 imported DOT만, 선택 `--check` |
| `inspect` | `--ir` | typed IR 읽기 |
| `visualize` | `--ir` 1회 이상, `--out` | offline Pele 출력 |
| `refine` | `--abstract --concrete --binding --out` | supplied symbolic IR erasure, 선택 `--check` |
| `mcp` | 없음 | stdio server |

MCP tool 이름은 `sgd_model`, `sgd_build`, `sgd_compile`, `sgd_inspect`, `sgd_visualize`, `sgd_refine`이다. Cache에서 실행될 수 있으므로 absolute path를 전달한다. `sgd_visualize.ir`는 배열이다. **MCP `sgd_refine`은 `out/check` 없이 read-only 결과를 반환한다.** CLI refine은 managed `refinement.json`을 쓰므로 두 인터페이스를 혼동하지 않는다.

`model`은 authority 검증 완료를 대신하지 않는다. 특히 v3–v5 model-only는 orbit, input oracle, Rust row binding을 수행하지 않는다. v6 모델만 보려면 참조한 row/control project를 따로 model한다. `compile --dot`는 v2–v6을 `TLC206`으로 거절한다.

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

모든 profile이 위 파일을 전부 생성하는 것은 아니다. Visualization은 별도 `index.html`, `structure.svg`, `structure.mmd`, `models.json`을 생성한다. source output과 view output을 나눠 관리하면 용도를 구분하기 쉽다.

## 안전한 재생성

최초 생성은 empty directory에서 한다. Nonempty unmanaged directory와 이전 inventory가 소유하지 않는 기존 file을 덮어쓰지 않는다. 재생성은 owned file을 갱신하고 더 이상 필요 없는 owned file을 지운다. target 제거·model-only 전환으로 남은 checker도 정리된다. 이 inventory는 application 검사 파일 목록이 아니다.

`--check`는 generated source의 exact bytes와 stable artifact/receipt fields를 비교한다. TLC log와 execution receipt의 변동 필드를 통째로 byte-compare하지는 않는다. 입력이 바뀌었는데 generated source bytes가 같아도 다른 stable evidence가 바뀌면 실패해야 한다.

## TLC104 상세 진단

현재 main에는 [#19](https://github.com/KimSeogyu/specification-guided-development/pull/19)의 `sgd-stale-output-v1` 진단이 있다. 기존 alpha archive는 업그레이드 전까지 이전 동작을 유지한다.

| 필드 | 내용 |
| --- | --- |
| `differences` | inventory 추가/삭제, missing/content, stable receipt 변경, invalid receipt |
| `sourceInventories` | 알려진 row plan/receipt에 기록된 application path 또는 model module의 변화 |
| `generatedSources` | `unchanged`, `changed`, `incomplete`, `not-generated` 상태와 개별 file 목록 |
| `nextAction` | 차이를 검토하고 명시적으로 일반 generation을 다시 실행 |

CLI는 JSON error와 optional `diagnostic`를 stderr에 쓰고 exit 2로 종료한다. MCP는 JSON text error 및 `isError:true`를 유지한다. Library에서는 `dist/compiler.js`가 export하는 `StaleOutputError`와 `StaleOutputDiagnosticSchema`를 사용할 수 있다.

과거 receipt가 잘못되었거나 없으면 source inventory를 추측하지 않고 `previous-unavailable`로 나타낸다. 기록된 path는 label이며 diagnostic이 그 path를 열어 새 source를 읽지는 않는다. Generated source byte equality는 semantic equivalence도, receipt-only refresh 허가도 아니다. 실패한 check는 output을 갱신하지 않는다.

## 중단된 생성 복구

`.sgd-output.lock`의 exclusive lease와 `.sgd-transaction.json`의 before/after bytes로 cooperating generator의 중단을 다룬다. Linux/macOS에서 같은 host/boot/PID namespace와 process start identity로 이전 owner가 실제 inactive임을 확인한 뒤 일반 generation이 복구할 수 있다.

`--check`는 journal을 재생하지 않는다. Lock이 오래되었다는 이유로 삭제하지 않는다. Edit된 bytes, symlink, unrelated file, 불명확한 process identity, 다른 host/boot, 지원 밖 platform은 manual inspection이 필요하다. 확인되지 않는 경우 별도 output directory를 사용하고 기존 자료를 보존한다.

이는 trusted local filesystem에서 process-termination recovery 계약이다. 모든 file의 publication이 한 atomic snapshot으로 보이는 것도 아니고 전원 장애 durability나 application data recovery도 아니다.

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

Generated v1 checker의 exit은 0(pass), 1(violation), 2(invalid input/source syntax)다. 이것은 compiler CLI의 error exit 2와 구분한다. native TS API shutdown의 `context canceled`만으로 성공/실패를 판단하지 말고 JSON diagnostics와 exit status를 읽는다. parser가 없으면 generated `typescript/package.json`의 dependencies를 설치한다.

근거: [CLI](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/cli.ts), [MCP](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/mcp.ts), [managed output](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/managed-output.ts), [stale 진단](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/src/output-check.ts), [복구 계약](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/docs/managed-output.md), [output tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-check.test.ts), [recovery tests](https://github.com/KimSeogyu/specification-guided-development/blob/67514ec9be6ac1279f6060c5c33dc74f54557923/tests/output-recovery.test.ts).
