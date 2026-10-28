# 네이티브 플러그인과 릴리즈 갱신

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English)

SGD는 Codex와 Claude Code에 독립적인 패키지를 제공한다. 이 페이지는 소스 커밋 `5c86aa0f8776ba81e94e7031572d7b5f0be5c5df`의 [v0.3.0-alpha.3](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.3.0-alpha.3)을 설명한다. 이번 릴리즈는 빌드 요약 스키마를 변경하고 사용하지 않는 리소스 검증기를 제거하며 격리된 패키징 워크플로를 추가한다. alpha.2의 Rust 도메인 API는 유지한다. 과거 Rust 분석기와 v5/v6 프로필은 복원하지 않는다. 폐기된 기능을 사용하는 애플리케이션은 갱신 전에 [도메인·이관 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%902)를 확인한다.

## 패키지 선택

| 배포물 | 공개 파일 | 용도 |
| --- | --- | --- |
| Codex, macOS arm64 | TAR.GZ와 ZIP | 독립 네이티브 플러그인 런타임 |
| Claude Code, macOS arm64 | TAR.GZ와 ZIP | 독립 네이티브 플러그인 런타임 |
| SDK | `specification-guided-development-0.3.0-alpha.3.tgz` | SDK와 CLI이며 완전한 네이티브 플러그인 배포물은 아님 |
| 릴리즈 기록 | `release-manifest.json` | 소스 커밋, 플랫폼, archive metadata와 배포 파일 무결성 |

사용할 호스트의 archive를 선택하고 릴리즈 manifest와 대조한다. 전체 파일과 실행 권한을 유지한다. 런처는 기록된 플랫폼과 다른 운영체제·CPU를 거부한다. 다른 호스트에서 소스를 빌드하는 것과 그 호스트의 설치형 패키지를 검증하는 것은 별개이다.

Node.js 22 이상, Java 17 이상, 고정된 TLC JAR을 사용한다. 도메인 생성에는 Lean 4.35.0 실행 파일의 절대 경로도 필요하다. 플러그인 런타임에는 TypeScript 7.0.2가 포함된다. Rust 생성과 최신성 검사에는 Rust 1.92.0과 같은 도구 체인의 rustfmt가 추가로 필요하다. Cargo는 생성된 crate를 빌드한다. TypeScript만 생성할 때는 이 Rust 도구가 필요하지 않다. 준비 도구와 런처는 이 사전 도구를 설치하거나 전역 에이전트 설정을 바꾸지 않는다.

## 준비와 활성화

선택한 archive를 독립 디렉터리에 풀고 해당 호스트의 marketplace 준비 도구를 실행한다.

```sh
node /absolute/extracted-plugin/scripts/prepare-marketplace.mjs \
  --host codex --plugin /absolute/extracted-plugin \
  --out /absolute/new-marketplace
```

Claude Code에는 `--host claude-code`를 사용한다. 출력 부모 디렉터리는 존재해야 하며 새 출력 경로는 압축을 푼 플러그인 밖에 있어야 한다. 준비 도구는 완전한 marketplace를 검증·복사하고 호스트의 설치 명령을 출력한다. 설치나 활성화는 수행하지 않는다. 디렉터리 소스를 직접 읽는 호스트를 포함해 사용하는 동안 marketplace를 유지한다.

Codex는 [고정 소스 설치 절차](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md#use-codex)를 따른다. Claude Code는 애플리케이션 프로젝트 루트에서 local scope를 사용하는 [별도 절차](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md#use-claude-code)를 따른다. 새 세션에서 번들 skill을 실행하고 실제 `sgd` MCP 호출을 확인한다. 의도한 프로젝트·사용자 활성화 범위를 보존한다.

## 버전 확인과 갱신

```sh
node dist/cli.js update-status --host codex --channel alpha
```

Claude Code에는 `--host claude-code`를 사용한다. 대응 MCP 도구는 `sgd_update_status`이다. 이 도구는 제한된 읽기 전용 요청으로 공개 릴리즈 metadata와 실행 중인 런타임을 비교하며 모든 설치 파일이나 활성 세션을 조사하지 않는다.

| 결과 | 의미 |
| --- | --- |
| `update-available` | 선택한 채널에 더 새로운 릴리즈가 있음 |
| `current` | 실행 중인 런타임이 선택한 릴리즈와 같음 |
| `ahead` | 실행 중인 런타임이 선택한 릴리즈보다 새로움 |
| `unknown` | metadata 또는 네트워크 접근만으로 판단할 수 없음 |

이 확인은 업데이트를 설치하거나 백그라운드 작업을 예약하지 않는다. 릴리즈 공개와 다운로드만으로 런타임은 바뀌지 않는다. 로컬 marketplace를 갱신할 때는 기존 등록 이름과 정규 플러그인 ID를 유지하고, 새 버전 디렉터리에 전체 payload를 둔다. 관련 catalogue 항목만 바꾸고 동시 변경은 거부하며 복구를 위해 이전 payload를 보존한다. [고정 소스 갱신 절차](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/plugins.md#update-a-local-marketplace)를 따른 뒤 새 세션의 버전과 MCP 동작을 확인한다.

디렉터리 marketplace는 릴리즈 archive를 스스로 다운로드하지 않는다. 적합한 원격 marketplace에는 Claude의 네이티브 자동 갱신 기능이 있지만 이 로컬 경로의 Codex 자동 배포는 확인되지 않았다. 애플리케이션 SDK pin은 별도 결정이다. 더 새 버전이 있다는 이유만으로 v5/v6 또는 Rust 애플리케이션을 갱신하지 않는다.

## alpha.3 호환성과 피드 선택

요약 응답을 읽는 코드나 리소스 검증기 import를 갱신하기 전에 [alpha.3 호환성 안내](https://github.com/KimSeogyu/specification-guided-development/wiki/Release%E2%80%900.3%E2%80%90Alpha%E2%80%903)를 확인한다. Claude alpha 피드는 하나의 정식 피드로 통합하고 별도 Parangsae 피드는 제거했다. 이 릴리즈 커밋의 `marketplace.json`은 여전히 alpha.2를 선택한다. alpha.3 공개만으로 고정 피드나 실행 중인 세션이 바뀌지는 않는다. alpha.3를 명시적으로 선택하려면 공개된 alpha.3 archive와 기존 로컬 marketplace 갱신 절차를 사용한다.

## 근거와 한계

이번 문서 작업에서는 공개 배포 파일 목록, 태그가 가리키는 소스, 변경 구현과 테스트를 읽었다. archive를 설치하거나 실행하지는 않았다. 소스에는 archive 파일 목록 비교와 소스 커밋을 기록하는 릴리즈 manifest가 추가되었다. 워크플로 소스를 읽은 사실을 이 문서 작업에서 실행한 결과로 간주하지 않는다. 이번 작업에서는 native Rust 테스트나 설치 호스트 수명주기 테스트를 재실행하지 않았다. 테스트 소스를 읽은 사실과 실행 결과를 구분한다.

패키지 실행, 설치 호스트 활성화, 모델·프로토콜 검사, 애플리케이션 통합은 구분한다. [검증 안내](https://github.com/KimSeogyu/specification-guided-development/blob/5c86aa0f8776ba81e94e7031572d7b5f0be5c5df/docs/verification.md)에는 필요한 도구와 조건부 skip을 명시한다. 도메인 증명 실패 시 제공한 Lean 실행 파일과 진단을 확인한다. 플랫폼 불일치에는 맞는 archive나 별도로 준비한 플랫폼 빌드를 사용한다. 서버가 플러그인 캐시에서 실행될 수 있으므로 프로젝트 경로는 MCP에 절대 경로로 전달한다.
