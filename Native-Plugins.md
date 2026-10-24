# 네이티브 플러그인과 릴리즈 갱신

**Language / 언어:** [한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Native-Plugins-English)

SGD는 Codex와 Claude Code에서 같은 모델링 도구를 사용할 수 있도록 런타임을 플러그인으로 배포한다. **v0.2.0-alpha.3**에는 읽기 전용 릴리즈 확인 기능과 Claude Code용 ZIP 패키지가 추가되었다. 이 문서는 공개 릴리즈의 커밋 `35bdcce5e5acf8abc9d29dc269e315f728457642`를 기준으로 한다.

## 공개 패키지

[alpha.3 릴리즈](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.3)는 **macOS arm64**용 완전한 패키지를 제공한다.

| 호스트 | 공개 archive 형식 |
| --- | --- |
| Codex | TAR.GZ |
| Claude Code | TAR.GZ와 ZIP |

릴리즈에는 `release-manifest.json`도 포함된다. 설치할 호스트와 플랫폼에 맞는 패키지를 선택하고 manifest와 대조한다. 패키지에는 런타임, 의존성, 숨김 호스트 manifest, native Rust analyzer가 들어 있다. 다른 위치로 옮길 때도 전체 구성과 실행 권한을 함께 보존한다.

소스 packager는 TAR.GZ와 ZIP을 만들 수 있다. 특정 릴리즈에서 실제로 사용할 수 있는 조합은 공개 asset 목록으로 확인한다. Windows Rust CI나 소스의 패키징 옵션만으로 다른 플랫폼의 네이티브 설치 지원까지 판단하지 않는다.

## 새 릴리즈 확인

alpha.3 소스를 빌드한 checkout에서는 다음 명령으로 확인한다.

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

기존 설치를 갱신할 때는 등록된 marketplace 이름, qualified plugin ID, 프로젝트 활성화 상태와 관련 없는 설정을 보존한다. 이전 payload도 복구용으로 남긴다. [소스 설치 가이드](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/docs/plugins.md#update-an-existing-local-marketplace)에 버전별 디렉터리와 catalogue 갱신 절차가 있다. 예제에는 alpha.2가 남아 있으므로 버전 문자열을 그대로 복사하지 말고 실제 대상 릴리즈와 해당 manifest를 선택한다.

승인된 갱신 후에는 새 호스트 세션이 실행한 런타임과 MCP 도구를 확인한다. 설치 목록, 기존 Desktop 세션, 애플리케이션의 SDK dependency pin, 실제 도구 호출을 처리하는 런타임은 서로 다른 버전일 수 있다. 기록된 Codex add 절차는 사용자 범위의 활성화를 일시적으로 바꿀 수 있어, 설치 절차에 활성화 범위 복원이 포함된다. 번들 preparer는 이 복원을 수행하지 않는다.

## 근거와 남은 범위

이번 Wiki 갱신에서는 릴리즈 기록, tag, 소스, 테스트와 hosted CI 결과를 읽었다. 패키지를 설치하거나 확인 명령을 직접 실행하지는 않았다. 릴리즈에 연결된 [core checks](https://github.com/KimSeogyu/specification-guided-development/actions/runs/40094824621)와 [Rust checks](https://github.com/KimSeogyu/specification-guided-development/actions/runs/40094824573)는 PR head `b5d745165e74526d9ea371293ad04178c86c1d7d`에서 성공했다.

릴리즈 노트는 ZIP/TAR payload 대조와 초기 standalone-preparation 실패 후 같은 archive bytes로 수행한 재검증을 기록한다. 최초 실패와 확인하지 못한 원인도 이력에 남긴다. 원격 marketplace 배포, 디렉터리 source 이관, 백그라운드 자동 설치, 기존 세션이 현재 제공하는 버전은 각 단계의 증거로 확인해야 한다.

alpha.2와 alpha.3 사이에는 compiler profile과 Pele 렌더링 변경이 없다. 따라서 기존 [모델 그림](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations)은 기록된 모델·렌더링 버전을 유지한다.

근거: [릴리즈](https://github.com/KimSeogyu/specification-guided-development/releases/tag/v0.2.0-alpha.3), [update checker](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/src/update-status.ts), [MCP 진입점](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/src/mcp.ts), [packager](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/plugins/package.mjs), [checker tests](https://github.com/KimSeogyu/specification-guided-development/blob/35bdcce5e5acf8abc9d29dc269e315f728457642/tests/update-status.test.ts).
