> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 채널을 사용하여 실행 중인 세션으로 이벤트 푸시하기

> 채널을 사용하여 MCP 서버에서 실행 중인 Claude Code 세션으로 메시지, 알림 및 웹훅을 푸시합니다. CI 결과, 채팅 메시지 및 모니터링 이벤트를 전달하여 Claude가 자리를 비웠을 때 반응할 수 있도록 합니다.

> [!NOTE]
>
> 채널은 [연구 미리보기](#research-preview)에 있으며 Anthropic 인증이 필요합니다(claude.ai 또는 Console API 키를 통해). Amazon Bedrock, Google Cloud의 Agent Platform 또는 Microsoft Foundry에서는 사용할 수 없습니다. Team 및 Enterprise 조직은 [명시적으로 활성화](#enterprise-controls)해야 합니다.

채널은 실행 중인 Claude Code 세션으로 이벤트를 푸시하는 MCP 서버이므로 Claude는 터미널에 없을 때 발생하는 일에 반응할 수 있습니다. 채널은 양방향일 수 있습니다. Claude는 이벤트를 읽고 동일한 채널을 통해 다시 회신합니다(채팅 브리지처럼). 이벤트는 세션이 열려 있는 동안에만 도착하므로 항상 켜진 설정의 경우 Claude를 백그라운드 프로세스 또는 지속적인 터미널에서 실행합니다.

새로운 클라우드 세션을 생성하거나 폴링될 때까지 기다리는 통합과 달리 이벤트는 이미 열려 있는 세션에 도착합니다. [채널이 어떻게 비교되는지](#how-channels-compare) 참조하세요.

채널을 플러그인으로 설치하고 자신의 자격증명으로 구성합니다. Telegram, Discord 및 iMessage는 연구 미리보기에 포함되어 있습니다.

Claude가 채널을 통해 회신할 때 터미널에서 인바운드 메시지를 볼 수 있지만 회신 텍스트는 볼 수 없습니다. 터미널에는 도구 호출과 확인(예: "전송됨")이 표시되고 실제 회신은 다른 플랫폼에 나타납니다.

Team, Enterprise 또는 Console 조직을 관리하는 경우 [조직에 대해 채널 활성화](#enterprise-controls)를 참조하세요. 자신의 채널을 구축하려면 [채널 참조](https://code.claude.com/docs/ko/channels-reference.md)를 참조하세요.

## 지원되는 채널

각 지원되는 채널은 [Bun](https://bun.sh)이 필요한 플러그인입니다. 실제 플랫폼을 연결하기 전에 플러그인 흐름의 실습 데모를 보려면 [fakechat 빠른 시작](#quickstart)을 시도하세요.

> [tab] Telegram
>
> 전체 [Telegram 플러그인 소스](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram)를 확인하세요.
>
> **1. Telegram 봇 만들기**
>
> Telegram에서 [BotFather](https://t.me/BotFather)를 열고 `/newbot`을 보냅니다. 표시 이름과 `bot`으로 끝나는 고유한 사용자 이름을 지정합니다. BotFather가 반환하는 토큰을 복사합니다.
>
> **2. 플러그인 설치**
>
> 터미널에서 `claude`를 실행하여 Claude Code를 시작한 다음 프롬프트에 다음을 입력합니다:
>
> ```
> /plugin install telegram@claude-plugins-official
> ```
>
> 설치가 실패하면 Claude Code가 보고하는 메시지와 일치시킵니다:
>
> * `Marketplace "claude-plugins-official" not found`: `/plugin marketplace add anthropics/claude-plugins-official`로 마켓플레이스를 추가한 다음 설치를 다시 시도합니다.
> * `Plugin "<name>" not found in marketplace "claude-plugins-official"`: 로컬에 있는 마켓플레이스 카탈로그 사본이 오래되었을 수 있습니다. `/plugin marketplace update claude-plugins-official`로 새로 고친 다음 설치를 다시 시도합니다. 재시도 후에도 같은 메시지가 출력되면 [마켓플레이스에서 플러그인을 찾을 수 없음](https://code.claude.com/docs/ko/plugins/troubleshooting.md#plugin-not-found-in-marketplace)을 참조하세요.
>
> 설치에서 설치 범위를 요청할 때 사용자 범위 옵션을 선택하여 플러그인이 모든 프로젝트에서 사용 가능하도록 합니다. 설치 요약을 확인합니다. `Run /reload-plugins to apply.`를 보고하면 [플러그인 변경 사항을 다시 시작하지 않고 적용](https://code.claude.com/docs/ko/plugins/cli-reference.md#reload-plugins)을 참조하여 플러그인의 구성 명령을 사용 가능하게 합니다.
>
> **3. 토큰 구성**
>
> BotFather의 토큰으로 구성 명령을 실행합니다:
>
> ```
> /telegram:configure <token>
> ```
>
> 이것은 `~/.claude/channels/telegram/.env`에 저장됩니다. Claude Code를 시작하기 전에 셸 환경에서 `TELEGRAM_BOT_TOKEN`을 설정할 수도 있습니다.
>
> **4. 채널이 활성화된 상태로 다시 시작**
>
> Claude Code를 종료하고 채널 플래그로 다시 시작합니다. 이것은 Telegram 플러그인을 시작하여 봇에서 메시지 폴링을 시작합니다:
>
> ```bash theme={null}
> claude --channels plugin:telegram@claude-plugins-official
> ```
>
> **5. 계정 페어링**
>
> Telegram을 열고 봇에 메시지를 보냅니다. 봇이 페어링 코드로 회신합니다.
>
> > [!NOTE]
> >
> > 봇이 응답하지 않으면 Claude Code가 이전 단계에서 `--channels`로 실행 중인지 확인하세요. 봇은 채널이 활성화된 동안에만 회신할 수 있습니다.
>
> Claude Code로 돌아가서 다음을 실행합니다:
>
> ```
> /telegram:access pair <code>
> ```
>
> 그런 다음 계정만 메시지를 보낼 수 있도록 액세스를 잠급니다:
>
> ```
> /telegram:access policy allowlist
> ```

> [tab] Discord
>
> 전체 [Discord 플러그인 소스](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord)를 확인하세요.
>
> **1. Discord 봇 만들기**
>
> [Discord Developer Portal](https://discord.com/developers/applications)로 이동하여 **New Application**을 클릭하고 이름을 지정합니다. **Bot** 섹션에서 사용자 이름을 만든 다음 **Reset Token**을 클릭하고 토큰을 복사합니다.
>
> **2. Message Content Intent 활성화**
>
> 봇의 설정에서 **Privileged Gateway Intents**로 스크롤하고 **Message Content Intent**를 활성화합니다.
>
> **3. 봇을 서버에 초대**
>
> **OAuth2 > URL Generator**로 이동합니다. `bot` 범위를 선택하고 다음 권한을 활성화합니다:
>
> * View Channels
> * Send Messages
> * Send Messages in Threads
> * Create Public Threads
> * Read Message History
> * Attach Files
> * Add Reactions
>
> 생성된 URL을 열어 봇을 서버에 추가합니다.
>
> **4. 플러그인 설치**
>
> 터미널에서 `claude`를 실행하여 Claude Code를 시작한 다음 프롬프트에 다음을 입력합니다:
>
> ```
> /plugin install discord@claude-plugins-official
> ```
>
> 설치가 실패하면 Claude Code가 보고하는 메시지와 일치시킵니다:
>
> * `Marketplace "claude-plugins-official" not found`: `/plugin marketplace add anthropics/claude-plugins-official`로 마켓플레이스를 추가한 다음 설치를 다시 시도합니다.
> * `Plugin "<name>" not found in marketplace "claude-plugins-official"`: 로컬에 있는 마켓플레이스 카탈로그 사본이 오래되었을 수 있습니다. `/plugin marketplace update claude-plugins-official`로 새로 고친 다음 설치를 다시 시도합니다. 재시도 후에도 같은 메시지가 출력되면 [마켓플레이스에서 플러그인을 찾을 수 없음](https://code.claude.com/docs/ko/plugins/troubleshooting.md#plugin-not-found-in-marketplace)을 참조하세요.
>
> 설치에서 설치 범위를 요청할 때 사용자 범위 옵션을 선택하여 플러그인이 모든 프로젝트에서 사용 가능하도록 합니다. 설치 요약을 확인합니다. `Run /reload-plugins to apply.`를 보고하면 [플러그인 변경 사항을 다시 시작하지 않고 적용](https://code.claude.com/docs/ko/plugins/cli-reference.md#reload-plugins)을 참조하여 플러그인의 구성 명령을 사용 가능하게 합니다.
>
> **5. 토큰 구성**
>
> 복사한 봇 토큰으로 구성 명령을 실행합니다:
>
> ```
> /discord:configure <token>
> ```
>
> 이것은 `~/.claude/channels/discord/.env`에 저장됩니다. Claude Code를 시작하기 전에 셸 환경에서 `DISCORD_BOT_TOKEN`을 설정할 수도 있습니다.
>
> **6. 채널이 활성화된 상태로 다시 시작**
>
> Claude Code를 종료하고 채널 플래그로 다시 시작합니다. 이것은 Discord 플러그인을 연결하여 봇이 메시지를 수신하고 응답할 수 있도록 합니다:
>
> ```bash theme={null}
> claude --channels plugin:discord@claude-plugins-official
> ```
>
> **7. 계정 페어링**
>
> Discord에서 봇에 DM을 보냅니다. 봇이 페어링 코드로 회신합니다.
>
> > [!NOTE]
> >
> > 봇이 응답하지 않으면 Claude Code가 이전 단계에서 `--channels`로 실행 중인지 확인하세요. 봇은 채널이 활성화된 동안에만 회신할 수 있습니다.
>
> Claude Code로 돌아가서 다음을 실행합니다:
>
> ```
> /discord:access pair <code>
> ```
>
> 그런 다음 계정만 메시지를 보낼 수 있도록 액세스를 잠급니다:
>
> ```
> /discord:access policy allowlist
> ```

> [tab] iMessage
>
> 전체 [iMessage 플러그인 소스](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage)를 확인하세요.
>
> iMessage 채널은 Messages 데이터베이스를 직접 읽고 AppleScript를 통해 회신을 보냅니다. macOS가 필요하며 봇 토큰이나 외부 서비스가 필요하지 않습니다.
>
> **1. 전체 디스크 액세스 권한 부여**
>
> `~/Library/Messages/chat.db`의 Messages 데이터베이스는 macOS로 보호됩니다. 서버가 처음 읽을 때 macOS는 액세스를 요청합니다. **Allow**를 클릭합니다. 프롬프트는 Terminal, iTerm 또는 IDE와 같이 Bun을 시작한 앱의 이름을 지정합니다.
>
> 프롬프트가 나타나지 않거나 Don't Allow를 클릭한 경우 **System Settings > Privacy & Security > Full Disk Access**에서 수동으로 액세스를 부여하고 터미널을 추가합니다. 이 권한이 없으면 서버가 `authorization denied`로 즉시 종료됩니다.
>
> **2. 플러그인 설치**
>
> 터미널에서 `claude`를 실행하여 Claude Code를 시작한 다음 프롬프트에 다음을 입력합니다:
>
> ```
> /plugin install imessage@claude-plugins-official
> ```
>
> 설치가 실패하면 Claude Code가 보고하는 메시지와 일치시킵니다:
>
> * `Marketplace "claude-plugins-official" not found`: `/plugin marketplace add anthropics/claude-plugins-official`로 마켓플레이스를 추가한 다음 설치를 다시 시도합니다.
> * `Plugin "<name>" not found in marketplace "claude-plugins-official"`: 로컬에 있는 마켓플레이스 카탈로그 사본이 오래되었을 수 있습니다. `/plugin marketplace update claude-plugins-official`로 새로 고친 다음 설치를 다시 시도합니다. 재시도 후에도 같은 메시지가 출력되면 [마켓플레이스에서 플러그인을 찾을 수 없음](https://code.claude.com/docs/ko/plugins/troubleshooting.md#plugin-not-found-in-marketplace)을 참조하세요.
>
> 설치에서 설치 범위를 요청할 때 사용자 범위 옵션을 선택하여 플러그인이 모든 프로젝트에서 사용 가능하도록 합니다.
>
> 설치 요약에서 `Run /reload-plugins to apply.`를 보고하더라도 여기서는 별도로 조치할 필요가 없습니다. 다음 단계에서 다시 시작하면 플러그인이 반영되기 때문입니다.
>
> **3. 채널이 활성화된 상태로 다시 시작**
>
> Claude Code를 종료하고 채널 플래그로 다시 시작합니다:
>
> ```bash theme={null}
> claude --channels plugin:imessage@claude-plugins-official
> ```
>
> **4. 자신에게 문자 보내기**
>
> Apple ID로 로그인한 모든 기기에서 Messages를 열고 자신에게 메시지를 보냅니다. 즉시 Claude에 도달합니다. 자체 채팅은 설정 없이 액세스 제어를 우회합니다.
>
> > [!NOTE]
> >
> > Claude가 보내는 첫 번째 회신은 터미널이 Messages를 제어할 수 있는지 묻는 macOS Automation 프롬프트를 트리거합니다. **OK**를 클릭합니다.
>
> **5. 다른 발신자 허용**
>
> 기본적으로 자신의 메시지만 통과합니다. 다른 연락처가 Claude에 도달하도록 하려면 해당 핸들을 추가합니다:
>
> ```
> /imessage:access allow +15551234567
> ```
>
> 핸들은 `+country` 형식의 전화번호 또는 `user@example.com`과 같은 Apple ID 이메일입니다.

## 빠른 시작

Fakechat은 공식적으로 지원되는 데모 채널로, localhost에서 채팅 UI를 실행하며 인증할 항목이나 구성할 외부 서비스가 없습니다.

fakechat을 설치하고 활성화하면 브라우저에 입력한 메시지가 Claude Code 세션에 도착합니다. Claude가 응답하면 그 응답이 다시 브라우저에 표시됩니다. fakechat 인터페이스를 테스트한 후에는 [Telegram](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram), [Discord](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord) 또는 [iMessage](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage)를 사용해 보십시오.

fakechat 데모를 사용해 보려면 다음이 필요합니다.

* claude.ai 계정 또는 Claude Console API 키로 [설치 및 인증](https://code.claude.com/docs/ko/quickstart.md#step-1-install-claude-code)된 Claude Code
* [Bun](https://bun.sh) 설치. 사전 빌드된 채널 플러그인은 Bun 스크립트입니다. `bun --version`으로 확인하고, 실패하면 [Bun을 설치](https://bun.sh/docs/installation)하십시오.
* **Team, Enterprise 또는 관리형 Console 조직**: 관리자가 관리형 설정에서 [채널을 활성화](#enterprise-controls)해야 합니다

**1. fakechat 채널 플러그인 설치**

터미널에서 `claude`를 실행하여 Claude Code를 시작한 다음, 프롬프트에 설치 명령을 입력합니다.

```text theme={null}
/plugin install fakechat@claude-plugins-official
```

설치에 실패하면 Claude Code가 보고하는 메시지에 맞게 조치합니다.

* `Marketplace "claude-plugins-official" not found`: `/plugin marketplace add anthropics/claude-plugins-official`로 마켓플레이스를 추가한 다음 설치를 재시도합니다.
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`: 마켓플레이스 카탈로그의 로컬 사본이 오래되었을 수 있습니다. `/plugin marketplace update claude-plugins-official`로 새로 고친 다음 설치를 재시도합니다. 재시도 후에도 같은 메시지가 출력되면 [Plugin not found in marketplace](https://code.claude.com/docs/ko/plugins/troubleshooting.md#plugin-not-found-in-marketplace)를 참조하십시오.

설치 과정에서 설치 범위를 묻는 경우, 모든 프로젝트에서 플러그인을 사용할 수 있도록 사용자 범위 옵션을 선택합니다.

설치 요약에 `Run /reload-plugins to apply.`가 표시되더라도 여기서는 조치할 필요가 없습니다. 다음 단계에서 재시작하면 플러그인이 로드되기 때문입니다.

**2. 채널을 활성화하여 재시작**

Claude Code를 종료한 다음, `--channels`와 함께 설치한 fakechat 플러그인을 전달하여 재시작합니다.

```bash theme={null}
claude --channels plugin:fakechat@claude-plugins-official
```

fakechat 서버가 자동으로 시작됩니다. 시작 화면에는 `plugin:fakechat@claude-plugins-official`의 메시지가 이 세션에 직접 주입된다는 채널 안내가 표시됩니다. 플러그인이 설치되지 않았거나 승인된 허용 목록에 없으면, 해당 안내 아래에 문제를 명시한 경고 줄이 나타납니다.

> [!TIP]
>
> `--channels`에 여러 플러그인을 공백으로 구분하여 전달할 수 있습니다.

**3. 메시지 보내기**

[http://localhost:8787](http://localhost:8787)에서 fakechat UI를 열고 메시지를 입력합니다.

```text theme={null}
what's in my working directory?
```

메시지가 Claude Code 세션에 도착합니다. 터미널에는 `← fakechat · web: what's in my working directory?`와 같은 수신 채널 줄로 표시되며, 모델은 플러그인의 범위가 지정된 서버 이름을 사용하는 `<channel source="plugin:fakechat:fakechat">` 이벤트로 이를 수신합니다. Claude는 메시지를 읽고 작업을 수행한 뒤 fakechat의 `reply` 도구를 호출합니다. Claude Code가 첫 번째 응답에 대한 권한을 요청하면 승인하십시오. 답변이 채팅 UI에 표시됩니다.

사용자가 터미널을 비운 사이 Claude가 권한 프롬프트를 만나면, 사용자가 응답할 때까지 세션이 일시 중지됩니다. [권한 릴레이 기능](https://code.claude.com/docs/ko/channels-reference.md#relay-permission-prompts)을 선언한 채널 서버는 이러한 프롬프트를 사용자에게 전달하여 원격으로 승인하거나 거부할 수 있게 합니다. 무인 사용의 경우 [`--dangerously-skip-permissions`](https://code.claude.com/docs/ko/permission-modes#skip-all-checks-with-bypasspermissions-mode)를 사용하면 대부분의 프롬프트를 건너뛸 수 있지만, 신뢰할 수 있는 환경에서만 사용하십시오. 그렇더라도 [어떤 모드에서도 자동 승인되지 않는 작업](https://code.claude.com/docs/ko/permission-modes.md#actions-no-mode-auto-approves)은 여전히 적용됩니다.

`-p`를 사용하여 비대화형 모드로 채널을 실행하면, 객관식 질문이나 플랜 모드 승인처럼 터미널 입력이 필요한 도구는 비활성화되므로 세션이 입력을 기다리며 멈추는 일이 없습니다.

## 보안

Telegram, Discord, iMessage 채널 플러그인은 다이렉트 메시지를 발신자 허용 목록과 대조하여 확인합니다. 다른 사람의 다이렉트 메시지는 해당 사용자를 목록에 추가한 후에만 세션에 도달합니다.

Telegram 및 Discord는 페어링으로 목록을 부트스트랩합니다:

1. Telegram 또는 Discord에서 봇을 찾고 메시지를 보냅니다.
2. 봇이 페어링 코드로 회신합니다.
3. Claude Code 세션에서 코드를 승인합니다.
4. 발신자 ID가 허용 목록에 추가됩니다.

iMessage는 다르게 작동합니다. 자신에게 문자를 보내면 자동으로 게이트를 우회하고 `/imessage:access allow`로 다른 연락처를 핸들로 추가합니다.

그 위에 `--channels`로 각 세션에서 활성화된 서버를 제어하고 조직은 [`channelsEnabled`](#enterprise-controls)로 가용성을 제어합니다. claude.ai Team 및 Enterprise 계획과 관리 설정을 배포하는 Console 조직에서 가능합니다.

`.mcp.json`에 있는 것만으로는 메시지를 푸시하기에 충분하지 않습니다. 서버도 `--channels`에서 명명되어야 합니다.

허용 목록은 채널이 선언하는 경우 [권한 릴레이](https://code.claude.com/docs/ko/channels-reference.md#relay-permission-prompts)도 게이트합니다. 채널을 통해 회신할 수 있는 모든 사람이 세션에서 도구 사용을 승인하거나 거부할 수 있으므로 해당 권한을 신뢰하는 발신자만 허용 목록에 추가하세요.

## 엔터프라이즈 제어

관리자는 사용자가 재정의할 수 없는 두 가지 [관리형 설정](https://code.claude.com/docs/ko/settings.md)을 통해 사용 가능 여부를 제어합니다. 기본값은 인증 방식에 따라 다릅니다.

* **claude.ai Team 및 Enterprise**: Owner가 [채널을 활성화](#enable-channels-for-your-organization)하기 전까지 채널이 차단됩니다.
* **API 키 인증을 사용하는 Anthropic Console**: 채널이 기본적으로 허용됩니다. 이 설정은 조직에서 관리형 설정을 배포하는 경우에만 필요합니다.

어떤 경우든 사용자가 `--channels`로 세션에 채널을 옵트인하기 전까지는 어떤 채널도 실행되지 않습니다.

| 설정 | 목적 | 구성되지 않은 경우 |
| :- | :- | :- |
| `channelsEnabled` | 마스터 스위치입니다. 채널이 메시지를 전달하려면 `true`여야 합니다. 꺼져 있으면 개발 플래그를 포함한 모든 채널이 차단됩니다. [조직에서 채널 활성화하기](#enable-channels-for-your-organization)를 참조하세요. | claude.ai Team 및 Enterprise: 채널이 차단됩니다. Console: 채널이 허용됩니다. 단, 조직에서 관리형 설정을 배포하는 경우에는 이 키가 설정될 때까지 채널이 차단됩니다 |
| `allowedChannelPlugins` | 채널이 활성화된 후 등록할 수 있는 플러그인을 지정합니다. 설정하면 Anthropic이 관리하는 목록을 대체합니다. | Anthropic 기본 목록이 적용됩니다 |

조직에 속하지 않은 Pro, Max, Ultra 사용자는 이러한 검사를 완전히 건너뜁니다. 채널을 사용할 수 있으며, 사용자는 세션별로 `--channels`를 사용해 옵트인합니다.

### 조직에서 채널 활성화하기

Owner 역할이 필요한 [**Organization settings > Claude Code > Channels**](https://claude.ai/admin-settings/claude-code)에서 조직의 채널을 활성화하거나, 관리형 설정에서 `channelsEnabled`를 `true`로 설정합니다.

활성화되면 조직의 사용자는 `--channels`를 사용하여 개별 세션에 채널 서버를 옵트인할 수 있습니다. 설정이 비활성화되어 있거나 설정되지 않은 경우에도 MCP 서버는 연결되고 해당 도구도 작동하지만, 채널 메시지는 도착하지 않습니다. 시작 시 경고가 표시되어 관리자에게 설정을 활성화하도록 요청하라고 사용자에게 안내합니다.

### 실행할 수 있는 채널 플러그인 제한하기

기본적으로 Anthropic이 관리하는 허용 목록에 있는 모든 플러그인은 채널로 등록할 수 있습니다. Team 및 Enterprise 플랜의 관리자는 관리형 설정에서 `allowedChannelPlugins`를 설정하여 해당 허용 목록을 자체 목록으로 대체할 수 있습니다. 이를 사용해 허용되는 공식 플러그인을 제한하거나, 자체 내부 마켓플레이스의 채널을 승인하거나, 두 가지를 모두 할 수 있습니다. 각 항목은 플러그인과 해당 플러그인이 속한 마켓플레이스를 지정합니다.

```json theme={null}
{
  "channelsEnabled": true,
  "allowedChannelPlugins": [
    { "marketplace": "claude-plugins-official", "plugin": "telegram" },
    { "marketplace": "claude-plugins-official", "plugin": "discord" },
    { "marketplace": "acme-corp-plugins", "plugin": "internal-alerts" }
  ]
}
```

빈 배열을 설정하면 허용 목록에서 모든 채널 플러그인이 차단되지만, 로컬 테스트를 위해 `--dangerously-load-development-channels`로 여전히 이 차단을 우회할 수 있습니다. 개발 플래그를 포함해 채널을 완전히 차단하려면 대신 `channelsEnabled`를 설정하지 않은 상태로 두세요.

이 설정에는 `channelsEnabled: true`가 필요합니다. 사용자가 목록에 없는 플러그인을 `--channels`에 전달하면 Claude Code는 정상적으로 시작되지만 채널은 등록되지 않으며, 시작 시 알림에서 해당 플러그인이 조직의 승인 목록에 없다고 설명합니다. v2 MCP 클라이언트 런타임에서는 Claude Code가 [프로토콜 리비전 2026-07-28을 협상하는 채널 서버를 등록하지 않기](https://code.claude.com/docs/ko/mcp.md#push-messages-with-channels) 때문에 채널 등록이 실패할 수도 있습니다.

## 연구 미리보기

채널은 연구 미리보기 기능입니다. 가용성은 점진적으로 출시되고 있으며 `--channels` 플래그 구문 및 프로토콜 계약은 피드백에 따라 변경될 수 있습니다.

미리보기 중에 `--channels` 및 `--dangerously-load-development-channels`는 `claude --help`에 나타나지 않습니다. 플래그는 나열되지 않았지만 작동합니다.

미리보기 중에 `--channels`는 Anthropic 유지 관리 허용 목록의 플러그인만 허용하거나 관리자가 [`allowedChannelPlugins`](#restrict-which-channel-plugins-can-run)을 설정한 경우 조직의 허용 목록에서만 허용합니다. [claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins)의 채널 플러그인은 기본 승인된 집합입니다. 유효한 허용 목록에 없는 것을 전달하면 Claude Code가 정상적으로 시작되지만 채널이 등록되지 않으며 시작 알림이 이유를 알려줍니다.

구축 중인 채널을 테스트하려면 `plugin:<name>@<marketplace>` 또는 `server:<name>` 형식으로 `--dangerously-load-development-channels`에 전달합니다. 구축하는 사용자 정의 채널 테스트에 대한 정보는 [연구 미리보기 중 테스트](https://code.claude.com/docs/ko/channels-reference.md#test-during-the-research-preview)를 참조하세요.

[Claude Code GitHub 저장소](https://github.com/anthropics/claude-code/issues)에서 문제 또는 피드백을 보고합니다.

## 채널이 어떻게 비교되는지

여러 Claude Code 기능이 터미널 외부의 시스템에 연결되며 각각 다른 종류의 작업에 적합합니다:

| 기능 | 수행하는 작업 | 좋은 점 |
| - | - | - |
| [클라우드 세션](https://code.claude.com/docs/ko/claude-code-on-the-web.md) | GitHub에서 복제된 새로운 클라우드 샌드박스에서 작업 실행 | 나중에 확인하는 자체 포함된 비동기 작업 위임 |
| [Claude Tag](https://claude.com/docs/claude-tag/overview) | 채널 또는 스레드의 `@Claude` 언급에서 클라우드 세션 생성 | 팀 대화에서 직접 작업 시작 |
| 표준 [MCP 서버](https://code.claude.com/docs/ko/mcp.md) | Claude는 작업 중에 쿼리합니다. 세션으로 푸시되는 것은 없습니다. | Claude에게 시스템을 읽거나 쿼리하기 위한 온디맨드 액세스 제공 |
| [Remote Control](https://code.claude.com/docs/ko/remote-control.md) | claude.ai 또는 Claude 모바일 앱에서 로컬 세션을 운전합니다. | 책상에서 멀리 있을 때 진행 중인 세션 조종 |

채널은 Claude가 아닌 소스의 이벤트를 이미 실행 중인 로컬 세션으로 푸시하여 해당 목록의 간격을 채웁니다.

* **채팅 브리지**: Telegram, Discord 또는 iMessage를 통해 휴대폰에서 Claude에 무언가를 물어보고 답변이 같은 채팅으로 돌아오는 동안 작업이 기계에서 실제 파일에 대해 실행됩니다.
* **[웹훅 수신기](https://code.claude.com/docs/ko/channels-reference.md#example-build-a-webhook-receiver)**: CI, 오류 추적기, 배포 파이프라인 또는 기타 외부 서비스의 웹훅이 Claude가 이미 파일을 열고 있고 디버깅 중인 것을 기억하는 곳에 도착합니다.

## 다음 단계

채널이 실행 중이면 다음 관련 기능을 살펴보세요:

* [자신의 채널 구축](https://code.claude.com/docs/ko/channels-reference.md) - 아직 플러그인이 없는 시스템의 경우
* [Remote Control](https://code.claude.com/docs/ko/remote-control.md) - 이벤트를 전달하는 대신 휴대폰에서 로컬 세션을 운전하기
* [세션 범위 예약 작업](https://code.claude.com/docs/ko/scheduled-tasks.md) - 푸시된 이벤트에 반응하는 대신 타이머에서 폴링하기
