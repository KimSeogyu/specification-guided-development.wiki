# 네이티브 플러그인과 릴리즈 갱신

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English)

SGD는 Codex와 Claude Code에서 같은 모델링 도구를 사용할 수 있도록 런타임을 플러그인으로 배포한다. **v0.2.0-alpha.4**에는 payload 보존 연산, 계약 비교, 간결한 MCP 응답과 개선된 marketplace 준비가 포함된다. 이 문서는 공개 릴리즈의 커밋 `2fc9b5247e003425bd7a161af8210e35d2643bfe`를 기준으로 한다.

## 공개 패키지

[alpha.4 릴리즈](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.4)는 **macOS arm64**용 완전한 패키지를 제공한다.

| 호스트 | 공개 archive 형식 |
| --- | --- |
| Codex | TAR.GZ |
| Claude Code | TAR.GZ와 ZIP |

릴리즈에는 `release-manifest.json`도 포함된다. 설치할 호스트와 플랫폼에 맞는 패키지를 선택하고 manifest와 대조한다. 패키지에는 런타임, 의존성, 숨김 호스트 manifest, native Rust analyzer가 들어 있다. 다른 위치로 옮길 때도 전체 구성과 실행 권한을 함께 보존한다.

소스 packager는 TAR.GZ와 ZIP을 만들 수 있다. 특정 릴리즈에서 실제로 사용할 수 있는 조합은 공개 asset 목록으로 확인한다. Windows Rust CI나 소스의 패키징 옵션만으로 다른 플랫폼의 네이티브 설치 지원까지 판단하지 않는다.

## 새 릴리즈 확인

alpha.4 소스를 빌드한 checkout에서는 다음 명령으로 확인한다.

```sh
node dist/cli.js update-status --host codex --channel alpha
```

Claude Code는 `--host claude-code`를 사용한다. 같은 기능의 MCP 호출은 다음과 같다.

```json
{
  "tool": "sgd_update_status",
  "arguments": { "host": "codex", "channel": "alpha" }
}
```

`stable`은 안정 릴리즈를 선택하고, `alpha`는 지원하는 숫자형 alpha 릴리즈와 안정 버전 승격을 함께 선택한다. 확인 대상은 **현재 실행 중인 SGD 런타임 버전**과 공개 GitHub 릴리즈·manifest metadata다.

| 결과 | 의미 |
| --- | --- |
| `update-available` | 선택한 채널에 더 새 버전이 있다. 현재 플랫폼의 archive 유무는 별도로 확인한다. |
| `current` | 실행 버전과 선택된 릴리즈 버전이 같다. |
| `ahead` | 실행 버전이 선택된 릴리즈보다 앞선다. |
| `unknown` | metadata나 네트워크 응답으로 상태를 확정할 수 없다. 모델링 작업은 계속한다. |

결과에는 현재 플랫폼과 아키텍처에 맞는 archive의 유무가 별도로 표시된다. archive 검증 수준은 `manifest-metadata-only`다. 실제 archive를 내려받아 내부를 검사하는 대신 metadata를 읽는다. 유효한 형식이 둘 다 있으면 Claude Code는 ZIP을, Codex는 TAR.GZ를 우선 선택한다.

요청 시간, 응답 크기, redirect, pagination에는 한도가 있다. 네트워크 실패, 요청 제한, 불완전한 데이터, 잘못된 metadata는 자동 재시도 없이 `unknown`으로 반환한다. 정상 종료한 CLI에서도 운영상의 `unknown`이 나올 수 있으므로 JSON의 `kind`를 확인한다. 네이티브 Skill은 도구를 사용할 수 있을 때 대화당 한 번 확인하고, 새 버전이 있으면 한 번 알리도록 안내한다.

## 설치된 플러그인 갱신

릴리즈 확인은 설치 상태와 호스트 설정을 그대로 둔다. 실제 갱신은 호스트의 네이티브 플러그인 절차로 수행한다. 디렉터리 marketplace는 먼저 완전한 새 payload와 갱신된 catalogue가 필요하다. auto-update 설정만으로 새 SGD archive를 가져오지는 못한다.

기존 설치를 갱신할 때는 등록된 marketplace 이름, qualified plugin ID, 프로젝트 활성화 상태와 관련 없는 설정을 보존한다. 이전 payload도 복구용으로 남긴다. [소스 설치 가이드](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/plugins.md#update-an-existing-local-marketplace)에 버전별 디렉터리와 catalogue 갱신 절차가 있다. 예제에는 alpha.3가 남아 있으므로 버전 문자열을 그대로 복사하지 말고 실제 대상 릴리즈와 해당 manifest를 선택한다.

승인된 갱신 후에는 새 호스트 세션이 실행한 런타임과 MCP 도구를 확인한다. 설치 목록, 기존 Desktop 세션, 애플리케이션의 SDK dependency pin, 실제 도구 호출을 처리하는 런타임은 서로 다른 버전일 수 있다. 기록된 Codex add 절차는 사용자 범위의 활성화를 일시적으로 바꿀 수 있어, 설치 절차에 활성화 범위 복원이 포함된다. 번들 preparer는 이 복원을 수행하지 않는다.

## 릴리즈 변경과 근거

[Alpha.4 통합 가이드](https://github.com/KimSeogyu/specification-guided-development/wiki/Release-Alpha-4)에서 payload 보존 연산, 계약 비교, 기본 MCP summary와 typed TLC 실패를 설명한다. 이전 whole-IR 응답을 사용하던 코드를 수정하기 전에 확인한다.

marketplace preparer는 ctime만 달라진 경우에는 거부하지 않으며 내용·identity·권한·inventory 검사는 유지한다. 이 릴리즈 커밋의 Claude alpha feed는 여전히 **alpha.3 ZIP**을 가리킨다. 대상 릴리즈 archive와 해당 manifest를 선택한다. 릴리즈 공개나 읽기 전용 상태 확인만으로 설치된 payload가 갱신되지는 않는다.

이번 문서 작업에서는 릴리즈, tag가 가리키는 커밋, 소스 변경과 구현을 읽었다. 패키지를 설치하거나 실행하지 않았다. 작성자가 기록한 복사 런타임·압축 해제 archive 검사는 [alpha.4 릴리즈 노트](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.4)에 있다. 설치된 호스트의 업그레이드, 이관, 백그라운드 배포, 현재 실행 버전은 별도의 관찰로 확인한다.

근거: [설치 가이드](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/docs/plugins.md), [marketplace preparer](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/plugins/prepare-marketplace.mjs), [Claude feed](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/marketplaces/claude-code/alpha/darwin-arm64/marketplace.json), [MCP 진입점](https://github.com/KimSeogyu/specification-guided-development/blob/2fc9b5247e003425bd7a161af8210e35d2643bfe/src/mcp.ts).
