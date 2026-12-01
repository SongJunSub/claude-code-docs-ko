> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# MCP를 통해 Claude Code를 도구에 연결하기

> Model Context Protocol을 사용하여 Claude Code를 도구에 연결하는 방법을 알아봅니다.

Claude Code는 AI 도구 통합을 위한 오픈 소스 표준인 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction)를 통해 수백 개의 외부 도구 및 데이터 소스에 연결할 수 있습니다. MCP 서버는 Claude Code에 도구, 데이터베이스 및 API에 대한 액세스를 제공합니다.

다른 도구(예: 이슈 추적기 또는 모니터링 대시보드)에서 채팅으로 데이터를 복사하는 자신을 발견할 때 서버를 연결하세요. 연결되면 Claude는 붙여넣은 내용에서 작업하는 대신 해당 시스템을 직접 읽고 작동할 수 있습니다.

첫 번째 서버를 연결하는 경우 단계별 안내를 위해 [MCP 빠른 시작](https://code.claude.com/docs/ko/mcp-quickstart.md)으로 시작하세요. 이 페이지는 전체 참고 자료입니다.

## MCP로 할 수 있는 것

MCP 서버가 연결되면 Claude Code에 다음을 요청할 수 있습니다:

* **이슈 추적기에서 기능 구현**: "JIRA 이슈 ENG-4521에 설명된 기능을 추가하고 GitHub에서 PR을 생성하세요."
* **모니터링 데이터 분석**: "Sentry와 Statsig을 확인하여 ENG-4521에 설명된 기능의 사용량을 확인하세요."
* **데이터베이스 쿼리**: "PostgreSQL 데이터베이스를 기반으로 기능 ENG-4521을 사용한 무작위 사용자 10명의 이메일을 찾으세요."
* **디자인 통합**: "Slack에 게시된 새로운 Figma 디자인을 기반으로 표준 이메일 템플릿을 업데이트하세요."
* **워크플로우 자동화**: "이 10명의 사용자를 새로운 기능에 대한 피드백 세션에 초대하는 Gmail 초안을 생성하세요."
* **외부 이벤트에 반응**: MCP 서버는 [채널](https://code.claude.com/docs/ko/channels.md)로도 작동할 수 있으며, 세션에 메시지를 푸시하므로 Claude는 자리를 비운 동안 Telegram 메시지, Discord 채팅 또는 webhook 이벤트에 반응할 수 있습니다.

## MCP 서버 찾기 및 구축

[Anthropic Directory](https://claude.ai/directory)에서 검토된 커넥터를 찾아보세요. Directory 커넥터는 Claude Code와 동일한 MCP 인프라를 사용하므로 `claude mcp add`를 사용하여 여기에 나열된 모든 원격 서버를 추가할 수 있습니다.

> [!WARNING]
>
> 연결하기 전에 각 서버를 신뢰할 수 있는지 확인하세요. 외부 콘텐츠를 가져오는 서버는 [프롬프트 주입 위험](https://code.claude.com/docs/ko/security.md#protect-against-prompt-injection)에 노출될 수 있습니다.

자신만의 서버를 구축하려면 프로토콜 기본 사항에 대한 [MCP 서버 가이드](https://modelcontextprotocol.io/docs/develop/build-server)와 인증, 테스트 및 Directory 제출에 대한 [Claude 커넥터 구축 문서](https://claude.com/docs/connectors/building)를 참조하세요.

공식 [`mcp-server-dev` 플러그인](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-server-dev)을 사용하여 Claude가 서버를 스캐폴드하도록 할 수도 있습니다.

**1. 플러그인 설치**

VS Code 확장 프로그램이나 데스크톱 앱에서는 이 단계 대신 [플러그인 설치](https://code.claude.com/docs/ko/plugins/install.md#install-a-plugin)를 따르세요. 터미널에서는 `claude`를 실행하여 Claude Code를 시작한 다음 프롬프트에 다음을 입력하세요:

```
/plugin install mcp-server-dev@claude-plugins-official
```

설치가 실패하면 Claude Code가 보고하는 메시지와 일치하는지 확인하세요:

* `Marketplace "claude-plugins-official" not found`: `/plugin marketplace add anthropics/claude-plugins-official`로 마켓플레이스를 추가한 다음 설치를 다시 시도하세요.
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`: 로컬에 있는 마켓플레이스 카탈로그 사본이 오래되었을 수 있습니다. `/plugin marketplace update claude-plugins-official`로 카탈로그를 새로 고친 다음 설치를 다시 시도하세요. 재시도 후에도 같은 메시지가 출력되면 [Plugin not found in marketplace](https://code.claude.com/docs/ko/plugins/troubleshooting.md#plugin-not-found-in-marketplace)를 참조하세요.

설치 요약에서 `Run /reload-plugins to apply.`를 보고하면 Claude Code가 해당 리로드를 실행합니다. 리로드에서 다음 메시지가 대화를 다시 읽을 것이라고 경고하면 `/reload-plugins --force`를 실행하세요.

**2. 빌드 스킬 실행**

```
/mcp-server-dev:build-mcp-server
```

Claude가 사용 사례에 대해 묻고 원격 HTTP 또는 로컬 stdio 서버를 스캐폴드합니다.

## MCP 서버 설치

MCP 서버는 필요에 따라 여러 가지 방법으로 구성할 수 있습니다.

### 옵션 1: 원격 HTTP 서버 추가

HTTP 서버는 원격 MCP 서버에 연결할 때 권장되는 옵션입니다. 클라우드 기반 서비스에서 가장 널리 지원되는 전송 방식입니다.

```bash theme={null}
# Basic syntax
claude mcp add --transport http <name> <url>

# Real example: Connect to Notion
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Example with Bearer token
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

`.mcp.json`, `~/.claude.json` 또는 `claude mcp add-json`에서 JSON으로 MCP 서버를 구성할 때 `type` 필드는 `http`의 별칭으로 `streamable-http`를 허용합니다. MCP 사양은 이 전송 방식에 `streamable-http`라는 이름을 사용하므로, 서버 문서에서 복사한 구성을 수정 없이 그대로 사용할 수 있습니다.

`url`은 있지만 `type`이 없는 JSON 항목은 구성 오류입니다. Claude Code는 `type`이 없는 항목을 stdio 서버로 읽기 때문입니다. Claude Code는 해당 서버를 건너뛰고 `MCP server "<name>" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry`를 보고합니다.

[Agent SDK](https://code.claude.com/docs/ko/agent-sdk/mcp.md) 애플리케이션이나 [데스크톱 앱](https://code.claude.com/docs/ko/desktop.md) 같은 SDK 호스트 애플리케이션만 인프로세스 `"type": "sdk"` 서버를 등록할 수 있습니다. Claude Code는 `.mcp.json`, `~/.claude.json` 또는 설정에 있는 `"type": "sdk"` 항목을 건너뛰고 `Skipped — MCP server "<name>" declares type "sdk", which only an SDK host application can register`를 보고합니다.

> [!NOTE]
>
> `--output-format stream-json` 실행에서 Claude Code는 건너뛴 `--mcp-config` 항목을 `system/init` 이벤트의 [`mcp_server_errors` 필드](https://code.claude.com/docs/ko/headless#stream-responses)에도 보고하므로, 스크립트에서 서버가 로드되지 않았음을 감지할 수 있습니다.

### 옵션 2: 원격 SSE 서버 추가

> [!WARNING]
>
> SSE(Server-Sent Events) 전송은 deprecated되었습니다. 가능한 경우 HTTP 서버를 대신 사용하세요.

일부 서비스는 여전히 SSE 엔드포인트만 제공합니다. 이러한 서비스는 [HTTP 서버](#option-1-add-a-remote-http-server)와 같은 `claude mcp add --transport http <name> <url>` 명령으로 추가합니다. Claude Code는 먼저 HTTP 전송을 시도하고, 서버가 이를 수락하지 않으면 SSE로 전환합니다. 자동 전환에는 Claude Code v2.1.265 이상이 필요합니다.

이전 버전을 사용하거나 SSE로 직접 연결하려면 대신 `--transport sse`를 전달하세요.

```bash theme={null}
# Basic syntax
claude mcp add --transport sse <name> <url>

# Real example: Connect to Asana
claude mcp add --transport sse asana https://mcp.asana.com/sse

# Example with authentication header
claude mcp add --transport sse private-api https://api.company.com/sse \
  --header "X-API-Key: your-key-here"
```

### 옵션 3: 로컬 stdio 서버 추가

Stdio 서버는 사용자 머신에서 로컬 프로세스로 실행됩니다. 직접적인 시스템 접근이 필요한 도구나 사용자 정의 스크립트에 적합합니다.

Claude Code는 생성된 서버의 환경에서 `CLAUDE_PROJECT_DIR`을 프로젝트 루트로 설정하므로, 서버는 작업 디렉터리에 의존하지 않고 프로젝트 상대 경로를 확인할 수 있습니다. 이는 훅이 `CLAUDE_PROJECT_DIR` 변수로 받는 것과 같은 디렉터리입니다. 서버 프로세스 내부에서 이 값을 읽으세요. 예를 들어 Node에서는 `process.env.CLAUDE_PROJECT_DIR`, Python에서는 `os.environ["CLAUDE_PROJECT_DIR"]`을 사용합니다.

`CLAUDE_PROJECT_DIR`은 안정적인 프로젝트 루트이며, 세션 도중 작업 디렉터리를 추가하거나 제거해도 변경되지 않습니다. 자체 파일 시스템 접근을 허용된 디렉터리 집합으로 제한하는 서버는 대신 MCP `roots/list` 요청을 구현해야 합니다. Claude Code는 `roots/list`에 세션의 시작 디렉터리와 `--add-dir`, `/add-dir` 또는 `additionalDirectories` 설정으로 부여한 모든 [추가 작업 디렉터리](https://code.claude.com/docs/ko/permissions.md#working-directories)를 응답합니다. 해당 집합이 변경되면 Claude Code는 `notifications/roots/list_changed`를 보냅니다.

이 변수는 Claude Code 자체 환경이 아니라 서버 환경에 설정되므로, 프로젝트 범위 `.mcp.json` 항목이나 `~/.claude.json`의 로컬 또는 사용자 범위 서버 항목의 `command` 또는 `args`에서 `${VAR}` 확장으로 이 변수를 참조하려면 `${CLAUDE_PROJECT_DIR:-.}` 같은 기본값이 필요합니다. 플러그인이 제공하는 MCP 구성은 `${CLAUDE_PROJECT_DIR}`을 직접 치환하므로 기본값이 필요하지 않습니다.

```bash theme={null}
# Basic syntax
claude mcp add [options] <name> -- <command> [args...]

# Real example: Add Airtable server
claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable \
  -- npx -y airtable-mcp-server
```

> [!NOTE]
>
> stdio 서버의 경우 `--`(이중 대시)는 `--transport`, `--env`, `--scope` 같은 Claude 자체 옵션과 서버를 실행하는 명령 및 인수를 구분합니다. `--` 뒤의 모든 내용은 변경 없이 서버에 전달됩니다.
>
> 예:
>
> * `claude mcp add --transport stdio myserver -- npx <MCP_SERVER_PACKAGE>` → `npx <MCP_SERVER_PACKAGE>`를 실행합니다
> * `claude mcp add --env KEY=value --transport stdio myserver -- python server.py --port 8080` → 환경에 `KEY=value`를 설정한 상태로 `python server.py --port 8080`을 실행합니다
>
> `--`가 없으면 Claude Code는 위의 `--port` 같은 서버 플래그를 자체 옵션으로 파싱하려고 합니다.
>
> `--env`는 여러 `KEY=value` 쌍을 허용합니다. 서버 이름이 `--env` 바로 뒤에 오면 CLI는 이름을 또 다른 쌍으로 읽고 거부하므로, `--env`와 서버 이름 사이에 `--transport stdio` 같은 다른 옵션을 하나 이상 배치하세요.

#### Claude Code가 stdio 서버를 중지하는 방법

세션이 종료될 때처럼 Claude Code가 stdio 서버 연결을 끊으면, 서버 프로세스에 시그널을 보내고 강제로 중지하기 전에 프로세스가 종료될 때까지 잠시 기다립니다. 서버가 종료 시 상태를 저장하거나 잠금 파일을 제거한다면, 플랫폼에 맞는 시그널을 처리하고 그 시간 안에 완료하세요.

* **macOS 및 Linux**: Claude Code는 `SIGINT`를 보내고, 100밀리초 후에도 프로세스가 실행 중이면 `SIGTERM`을, 그로부터 400밀리초 후에는 `SIGKILL`을 보냅니다.
* **Windows**: Claude Code는 서버의 stdin을 닫고, 300밀리초 후에도 프로세스가 실행 중이면 서버의 프로세스 트리를 종료합니다.

v2.1.296 이전에는 Windows의 Claude Code가 먼저 stdin을 닫거나 기다리지 않고 서버의 프로세스 트리를 즉시 종료했습니다.

### 옵션 4: 원격 WebSocket 서버 추가

WebSocket 서버는 지속적인 양방향 연결을 유지하므로, 요청 없이도 Claude에 이벤트를 푸시하는 원격 MCP 서버에 적합합니다. 서버가 요청에만 응답한다면 HTTP를 대신 사용하세요. HTTP는 OAuth와 `claude mcp add --transport` 플래그를 지원하지만, WebSocket은 둘 다 지원하지 않습니다.

WebSocket 서버는 `.mcp.json`에서 또는 `claude mcp add-json`으로 구성합니다.

```bash theme={null}
claude mcp add-json events-server \
  '{"type":"ws","url":"wss://mcp.example.com/socket","headers":{"Authorization":"Bearer YOUR_TOKEN"}}'
```

`type: "ws"` 항목은 `http`와 동일한 `url`, `headers`, `headersHelper`, `timeout`, `alwaysLoad` 필드를 허용합니다. 인증은 헤더로만 가능하므로 `headers`에 정적 토큰을 전달하거나 [`headersHelper`](#use-dynamic-headers-for-custom-authentication)로 연결 시점에 토큰을 생성하세요. `claude mcp add --transport` 플래그는 `ws`를 허용하지 않습니다.

### 다른 클라이언트용으로 작성된 설정 지침에서 서버 추가

MCP 서버는 Claude Code 전용이 아니므로, 서버의 설정 지침이 Claude Desktop, Cursor 또는 다른 MCP 클라이언트용으로 작성되어 `claude mcp add` 명령을 제공하지 않을 수 있습니다. 서버를 추가하려면 해당 지침에서 URL, 실행 명령 또는 JSON 블록을 찾습니다:

* **URL**(예: `https://mcp.example.com/mcp`): 서버가 원격입니다.
* **실행 명령** (예: `npx -y <MCP_SERVER_PACKAGE>`): 서버가 사용자 컴퓨터에서 실행됩니다.
* **`mcpServers` JSON 블록**: 다른 클라이언트의 설정 파일용으로 작성된 구성입니다.

각각은 [MCP 서버 설치](#installing-mcp-servers)의 네 가지 옵션이 받는 입력 중 하나입니다. 아래에서 가지고 있는 형태를 찾아 Claude Code가 허용하는 명령으로 변환하세요. 각 명령은 `--scope project` 또는 `--scope user`를 추가하지 않으면 [로컬 범위](#local-scope)에 기록됩니다.

#### URL에서 서버 추가

URL은 서버가 원격임을 의미합니다. `https://` 엔드포인트의 경우 `--transport http`로 추가하거나, 지침에서 엔드포인트가 SSE를 사용한다고 하면 [옵션 2](#option-2-add-a-remote-sse-server)를 따르세요. `wss://` 엔드포인트의 경우 `--transport`가 `ws`를 허용하지 않으므로 [옵션 4](#option-4-add-a-remote-websocket-server)를 대신 사용하세요.

```bash theme={null}
claude mcp add --transport http example https://mcp.example.com/mcp
```

지침에서 API 키나 토큰 헤더도 제공한다면 [옵션 1](#option-1-add-a-remote-http-server)에 표시된 대로 `--header`로 전달하세요.

#### `npx`, `uvx` 또는 바이너리 명령에서 서버 추가

실행 명령은 서버가 로컬 stdio 프로세스로 실행됨을 의미합니다. 전체 명령을 `--` 뒤에 두면 Claude Code가 `-y` 같은 플래그를 자체 옵션으로 읽지 않고 서버를 시작하는 명령에 전달합니다. 지침에서 요구하는 환경 변수는 서버 이름 뒤, `--` 앞에 `--env`로 전달하세요.

```bash theme={null}
claude mcp add <name> --env <KEY>=<value> -- npx -y <MCP_SERVER_PACKAGE>
```

`--` 구분자는 [옵션 3](#option-3-add-a-local-stdio-server)에서 자세히 다룹니다.

#### `mcpServers` JSON 블록에서 서버 추가

Claude Desktop 같은 다른 MCP 클라이언트용으로 작성된 `mcpServers` 블록은 Claude Code가 읽는 것과 같은 래퍼 키와 항목 형태를 사용합니다. `claude mcp add-json`에는 래퍼가 아니라 `mcpServers` 내부의 객체를 전달하세요. 다음 두 가지 항목은 먼저 수정해야 합니다.

* **`type`이 없는 `url`**: 엔드포인트에 맞게 `"type": "http"`, `"type": "sse"` 또는 `"type": "ws"`를 추가하세요. Claude Code는 `type`이 없는 항목을 stdio 서버로 읽으므로, `type`이 없는 `url` 항목은 실패합니다.
* **문자, 숫자, 하이픈, 밑줄 이외의 문자가 포함된 키**: 해당 문자만 사용하는 서버 이름을 선택하세요. 그 외의 경우에는 키가 서버 이름이 됩니다.

예를 들어 다음 블록은:

```json theme={null}
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "<MCP_SERVER_PACKAGE>"]
    }
  }
}
```

다음 명령이 됩니다.

```bash theme={null}
claude mcp add-json example '{"command":"npx","args":["-y","<MCP_SERVER_PACKAGE>"]}'
```

셸 이스케이프와 `add-json`의 `--scope` 플래그는 [JSON 구성에서 MCP 서버 추가](#add-mcp-servers-from-json-configuration)에서 다룹니다. 대신 팀과 서버를 공유하려면 `--scope project`를 추가하거나, 프로젝트 루트의 `.mcp.json`에서 `mcpServers` 아래에 항목을 추가하고 커밋하세요. Claude Code가 해당 파일을 로드하고 승인하는 방법은 [프로젝트 범위](#project-scope)에서 다룹니다.

각 `claude mcp add` 및 `claude mcp add-json` 명령은 성공 시 `Added ...` 줄을 출력합니다. Claude Code가 연결되었는지 확인하려면 `claude mcp get <name>`을 실행하세요. 이 명령이 표시하는 상태와 `.mcp.json` 서버의 승인 단계는 [서버 상태](#server-status)에서 다룹니다.

### 서버 관리

구성이 완료되면 다음 명령으로 MCP 서버를 관리할 수 있습니다.

```bash theme={null}
# List all configured servers
claude mcp list

# Get details for a specific server
claude mcp get notion

# Remove a server
claude mcp remove notion

# (within Claude Code) Check server status
/mcp
```

원격 서버를 제거하면 Claude Code는 해당 서버에 대해 저장한 OAuth 토큰과 클라이언트 등록도 삭제합니다. Claude Code는 토큰을 발급한 인가 서버에서 토큰을 취소하지 않습니다. 인가 서버가 취소를 지원하는 경우 토큰을 취소하려면 `claude mcp remove <name>` 전에 셸에서 [`claude mcp logout <name>`](#authenticate-from-the-command-line)을 실행하세요.

#### 서버 상태

`claude mcp add`는 `Added ...` 줄을 출력하여 추가가 성공했음을 확인하며, 이는 구성이 기록되었음을 의미합니다. 명령이 대신 `was not saved` 메시지를 출력하면 [MCP 서버가 저장되거나 제거되지 않음](https://code.claude.com/docs/ko/errors.md#mcp-server-was-not-saved-or-removed)을 참조하고, `may not have been saved` 메시지의 경우 [MCP 서버가 저장되거나 제거되지 않았을 수 있음](https://code.claude.com/docs/ko/errors.md#mcp-server-may-not-have-been-saved-or-removed)을 참조하세요.

`claude mcp list`는 나열하는 각 서버 옆에 `✔ Connected`, `! Needs authentication`, `✘ Failed to connect` 같은 상태를 표시합니다. 실패 상태는 Claude Code가 해당 서버에 연결할 수 없었다는 의미이며, list 명령이 실패했다는 의미가 아닙니다.

다음 목록의 상태는 연결 시도가 아니라 구성 결정을 보고하므로, Claude Code는 서버에 연결하지 않고 이를 출력합니다.

* ``⏸ Pending approval (run `claude` to approve)``: 아직 승인하지 않은 `.mcp.json`의 프로젝트 범위 서버입니다. Claude Code는 이를 `claude mcp list`와 `claude mcp get <name>` 모두에 표시합니다. `claude`를 대화형으로 실행하여 검토하고 승인하세요.
* `✘ Rejected (see disabledMcpjsonServers in settings)`: [`disabledMcpjsonServers`](https://code.claude.com/docs/ko/settings-reference#disabledmcpjsonservers) 항목이 거부하는 `.mcp.json` 서버입니다. Claude Code는 이를 `claude mcp get <name>`에만 표시합니다.
* `⊘ Disabled for this project (re-enable via /mcp)`: 프로젝트의 [`disabledMcpServers`](#disable-a-server-without-removing-it) 목록에 지정된 서버입니다. Claude Code는 이를 `claude mcp list`와 `claude mcp get <name>` 모두에 표시합니다. `/mcp` 패널에서 서버를 다시 켜세요.
* `✘ Blocked by enterprise managed policy`: 조직의 정책 중 하나가 거부하는 서버입니다. Claude Code는 이를 `claude mcp list`와 `claude mcp get <name>` 모두에 표시합니다. [관리형 MCP 구성](https://code.claude.com/docs/ko/managed-mcp.md#how-restrictions-appear-to-users)의 허용 목록, 거부 목록 또는 기타 제한으로 차단된 서버는 이 상태로 표시되지 않고 두 명령 모두에서 숨겨집니다. 어떤 정책이 서버를 차단하는지 관리자에게 문의하세요.

#### 프로젝트 서버 승인과 워크스페이스 신뢰

`claude mcp list`와 `claude mcp get`은 워크스페이스에서 `claude`를 실행하고 워크스페이스 신뢰 대화상자를 수락하여 워크스페이스를 신뢰하기 전까지는, 저장소에 체크인되지 않은 설정 파일에서만 `.mcp.json` 승인을 읽습니다. 복제된 저장소는 자체 서버를 승인할 수 없습니다. 프로젝트의 `.claude/settings.json`에 커밋된 [`enableAllProjectMcpServers`](https://code.claude.com/docs/ko/settings-reference#enableallprojectmcpservers) 또는 [`enabledMcpjsonServers`](https://code.claude.com/docs/ko/settings-reference#enabledmcpjsonservers)는 신뢰되지 않은 폴더에서 무시되며, 서버는 연결되어 상태 확인을 받는 대신 `⏸ Pending approval` 상태로 유지됩니다.

다음 소스의 승인은 신뢰되지 않은 폴더에서도 계속 적용됩니다.

* 사용자의 `~/.claude/settings.json`
* 관리형 설정
* `--settings`로 전달된 설정

Claude Code는 추적되지 않는 `.claude/settings.local.json`의 승인도 적용하지만, 파일이 추적되는지 확인하기 위해 git을 실행하며 이 확인은 [신뢰된 폴더](https://code.claude.com/docs/ko/permissions.md#project-allow-rules-and-workspace-trust)에서만 실행합니다. 한 번도 신뢰한 적 없는 폴더에서는 Claude Code가 파일의 승인을 적용하기 전에 신뢰 대화상자를 기다립니다. 단, 해당 폴더가 사용자 자신의 구성 홈, 즉 홈 디렉터리이거나 `.claude`를 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ko/env-vars)로 설정한 디렉터리인 경우는 예외입니다. v2.1.207 이전에는 Claude Code가 한 번도 신뢰한 적 없는 폴더에서도 추적되지 않는 `.claude/settings.local.json`의 승인을 적용했습니다.

모든 설정 파일의 `disabledMcpjsonServers` 항목은 여전히 서버를 거부합니다.

#### 서버 상태 세부 정보

`/mcp`(그 안의 서버 메뉴 포함)와 [`/plugin`](https://code.claude.com/docs/ko/plugins/install) 관리자에서는 이전에 사용한 원격 HTTP 또는 SSE 서버에 `cached 2h ago · connects on first use · 5 tools` 같은 `cached` 상태가 표시될 수 있습니다. 이는 Claude Code가 시작 시 연결하는 대신 이전 세션에서 저장된 디스커버리 캐시에서 서버의 도구 목록을 로드했다는 의미이며, Claude Code는 Claude가 서버의 도구 중 하나를 처음 호출할 때 서버에 연결합니다. 도구는 첫 메시지부터 사용할 수 있으므로 별도로 할 일은 없습니다. 디스커버리 캐시와 `cached` 상태에는 Claude Code v2.1.221 이상이 필요합니다.

디스커버리 캐시는 점진적 롤아웃으로 계정에 활성화된 경우를 제외하고 기본적으로 꺼져 있습니다. 켜려면 [`MCP_DISCOVERY_CACHE=1`](https://code.claude.com/docs/ko/env-vars)을 설정하고, 롤아웃으로 활성화된 경우에도 끈 상태로 유지하려면 `0`으로 설정하세요. v2.1.238 이전에는 캐시가 기본적으로 켜져 있었습니다.

`/mcp`의 서버 메뉴에서 **Disable** 또는 **Clear authentication**을 선택하면 Claude Code는 해당 서버의 캐시 항목도 삭제합니다. **Reconnect**도 연결되었거나 실패한 서버에서는 항목을 삭제합니다. `cached` 서버에서 **Reconnect**는 서버를 즉시 연결하고 항목을 유지합니다. 항목을 삭제한 후 Claude Code가 다음에 서버에 연결할 때는 캐시가 아닌 서버에서 도구 목록을 가져옵니다.

##### 연결 실패와 구성되지 않은 서버

서버 상태가 `✘ Failed to connect`이면 `claude mcp list`는 해당 상태가 표시된 줄에 실패 세부 정보를 덧붙이고, `claude mcp get <name>`은 이를 `Issue:` 줄에 표시합니다. 세부 정보는 HTTP 상태 또는 오류 코드와 서버가 반환한 오류 텍스트입니다. `/mcp`의 서버 세부 정보 보기에도 `Issue:` 행에 동일한 서버 보고 텍스트가 포함됩니다.

Claude Code는 이 세부 정보에서 자격 증명처럼 보이는 텍스트를 마스킹하며, 비밀 정보를 포함할 수 있는 확장된 서버 URL은 절대 포함하지 않습니다. Claude Code는 `✘ Connection error` 상태에는 세부 정보를 덧붙이지 않습니다. 그곳에 출력될 예외 텍스트에 해당 URL이 포함될 수 있기 때문입니다.

`/mcp`에서 인증을 완료했는데도 연결이 HTTP 상태 또는 전송 오류 코드와 함께 실패하면, Claude Code는 시도 후 출력하는 메시지에 해당 코드와 서버 URL의 출처(origin)를 추가합니다. 출처는 스킴과 호스트이며, URL에 포트가 지정된 경우 포트도 포함합니다(예: `https://mcp.example.com`).

* 경로와 쿼리는 해당 메시지에 절대 나타나지 않습니다.
* 로컬, 프로젝트 또는 사용자 [범위](#mcp-installation-scopes)나 관리형 MCP 구성에 있는 서버의 경우, 출처는 해당 구성에 작성된 그대로의 호스트를 표시하므로 호스트의 `${VAR}` 참조는 메시지에서 확장되지 않습니다.
* 상태나 오류 코드가 없는 실패의 경우, Claude Code는 출처 없이 오류 텍스트를 표시합니다.

구성의 `url`이 비어 있는 원격 서버는 `/mcp`, `claude mcp list`, [`/plugin`](https://code.claude.com/docs/ko/plugins/install) 관리자에서 `not configured`로 표시되며, Claude Code는 해당 서버에 연결을 시도하지 않습니다. 플러그인은 나중에 구성할 커넥터를 위해 이와 같은 자리 표시자 항목을 포함할 수 있으므로, Claude Code는 이를 오류나 설정 문제로 보고하지 않습니다. `/mcp`의 서버 세부 정보 보기에는 `No URL configured for this server`가 표시됩니다. 연결하려면 항목의 `url`을 설정하세요.

#### 구성 경고

Claude Code는 아래의 구성 문제에 대해 경고합니다. 각 항목은 Claude Code가 확인하는 내용과 경고를 해소하는 방법을 설명합니다.

* **숨겨진 공백**: MCP 구성 값에 숨겨진 선행 또는 후행 공백이 있으면 Claude Code가 경고합니다. 이는 흔히 후행 줄바꿈이 포함된 토큰을 붙여넣을 때 발생합니다. Claude Code는 `command`, `url`, 각 `args` 항목, 그리고 `env`와 `headers` 아래의 값과 키 이름을 확인합니다. Claude Code는 `claude mcp list` 출력과 `/mcp`에 경고를 표시하며, 값을 그대로 출력하지 않고 영향을 받는 필드의 이름만 표시합니다(예: `Leading or trailing whitespace in: headers.Authorization`). Claude Code는 공백을 제거하지 않고 작성된 값을 그대로 사용하므로, 구성을 편집하여 공백을 제거하세요.
* **여러 범위에서 같은 이름 사용**: 같은 서버 이름을 서로 다른 엔드포인트로 둘 이상의 [범위](#mcp-installation-scopes)에 정의하면, Claude Code는 `claude mcp list` 출력과 `/mcp`에서 충돌을 경고합니다. Claude Code는 OAuth 로그인을 엔드포인트별로 저장하므로, 한 프로젝트에서 로드되는 정의를 인증하더라도 다른 정의가 로드되는 프로젝트에서는 별도로 로그인해야 합니다. 원하는 엔드포인트를 유지하고 나머지는 `claude mcp remove <name> --scope <scope>`로 제거하세요. 경고에서 Claude Code는 각 범위의 엔드포인트를 구성에 작성된 그대로, [`${VAR}` 참조](#environment-variable-expansion-in-mcp-json)를 확장하지 않고 인용하므로 API 키 같은 확인된 값은 절대 표시하지 않습니다.
* **예약된 이름**: Claude Code는 `workspace`, `claude-in-chrome`, `computer-use`, `Claude Preview`, `Claude Browser`를 포함한 내장 서버의 이름을 예약합니다. 구성에서 예약된 이름으로 서버를 정의하면 Claude Code는 로드 시 이를 건너뛰고 이름을 변경하라는 경고를 표시합니다. `claude mcp add`는 예약된 이름을 오류와 함께 거부합니다. `Claude Preview`와 `Claude Browser`는 모두 [Claude Code 데스크톱 앱의 미리보기 창](https://code.claude.com/docs/ko/desktop.md#preview-your-app)이 사용하는 내장 서버를 가리킵니다.
* **누락된 환경 변수**: 서버 구성의 [`${VAR}` 참조](#environment-variable-expansion-in-mcp-json)가 설정되지 않았고 `:-default`도 없는 변수를 지정하면, Claude Code는 `claude mcp list` 출력과 `/mcp`에서 해당 변수 이름을 표시하며 경고하고, `${VAR}` 텍스트를 확장하지 않은 채로 서버를 로드합니다. 변수를 설정하거나 `${VAR:-default}` 폴백을 추가하세요. 원격 서버의 `url`과 `headers`에서는 일부 자격 증명 변수가 경고 없이 대신 [빈 값으로 읽힙니다](#credential-variables-that-read-as-empty).

#### 도구 가용성

`/mcp` 패널은 연결된 각 서버 옆에 도구 수를 표시하고, tools 기능을 알리지만 도구를 노출하지 않는 서버를 표시합니다.

##### 클라우드 세션의 도구 수

[클라우드 세션](https://code.claude.com/docs/ko/claude-code-on-the-web.md)에서 `3 of 13 tools available` 같은 수는 Claude가 나머지 10개를 사용할 수 없다는 의미입니다. 다음을 비롯한 원인을 확인하세요.

* **저장소의 `.claude/settings.json`에 있는 거부 규칙이 해당 도구나 서버 전체를 지정하는 경우**: [세션이 해당 파일을 읽는다면](https://code.claude.com/docs/ko/settings.md#settings-in-cloud-sessions) [규칙](https://code.claude.com/docs/ko/permissions.md#mcp)을 제거하세요
* **도구의 전체 이름이 128자를 초과하는 경우**: [이름이 너무 긴 경우의 단계](https://code.claude.com/docs/ko/errors.md#mcp-tool-name-over-128-characters)를 따르세요
* **서버가 Claude가 아닌 자체 인터페이스용으로 도구를 나열하는 경우**: 서버를 관리하고 있다면 도구의 `_meta.ui.visibility`에 `model`을 추가하여 Claude에 도구를 제공하세요. 그렇지 않다면 수정할 것이 없습니다.

##### 아직 연결 중인 서버의 도구

요청에 백그라운드에서 아직 연결 중인 서버의 도구가 필요하면, Claude는 계속하기 전에 해당 서버를 기다립니다. 대기 방식은 구성에 따라 다릅니다.

* **기본값인 [도구 검색](#scale-with-mcp-tool-search) 사용 시**: 대기는 `ToolSearch` 호출 내부에서 이루어집니다.
* **도구 검색 미사용 시**: Claude는 대신 `WaitForMcpServers` 도구를 사용합니다. 도구 검색이 없는 구성에는 `ENABLE_TOOL_SEARCH=false`와 Google Cloud의 Agent Platform에서 Claude Opus 4.5, Claude Sonnet 4.5, Claude Haiku 4.5보다 이전인 모델이 포함됩니다. `ANTHROPIC_BASE_URL` 게이트웨이의 경우 [LLM 게이트웨이를 통한 도구 검색](#tool-search-through-a-gateway)을 참조하세요.
* **Microsoft Foundry의 [Azure 호스팅 배포](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)**: Claude Code는 API를 통해서만 배포의 서버 측 거부를 알 수 있으므로, Claude는 `WaitForMcpServers`가 아닌 도구 검색 경로로 시작합니다. Claude Code가 해당 배포를 [사전 로딩](#scale-with-mcp-tool-search)으로 전환한 후에는 연결을 완료한 서버의 도구를 Claude의 다음 요청에서 사용할 수 있습니다.

도구 검색이 활성화된 상태에서 Claude가 작업하는 동안 서버 연결이 완료되면, Claude Code는 같은 턴의 다음 요청에서 해당 서버의 도구 이름을 Claude에 알려 줍니다. 그러면 Claude는 사용자의 다음 메시지를 기다리지 않고 해당 도구를 검색하고 호출할 수 있습니다.

세션을 재개한 후에는 도구의 MCP 서버가 아직 연결 중인 동안에도 Claude가 저장된 대화의 도구를 호출할 수 있습니다. 서버가 첫 번째 연결 시도 중이면 Claude Code는 호출을 최대 10초 동안 보류했다가 도구를 사용할 수 있게 되면 실행합니다. 서버가 제시간에 연결되지 않으면 호출은 `No such tool available` [도구 오류](https://code.claude.com/docs/ko/errors.md#no-such-tool-available)로 실패합니다.

### 서버를 제거하지 않고 비활성화

`/mcp` 패널에서 서버를 끄면 구성을 잃지 않고 Claude Code가 해당 서버에 연결하지 않도록 할 수 있습니다. Claude Code는 여전히 `/mcp`에 서버를 비활성화됨으로 표시하여 나열합니다.

서버를 전환하면 Claude Code는 `~/.claude.json`에 프로젝트별로 선택을 기록하며, 서로 겹치지 않는 서버 집합을 다루는 두 목록 중 하나에 기록합니다.

* `disabledMcpServers`: 사용자가 구성한 서버, 플러그인 서버, 조직이 [관리형 설정을 통해 제공하는](https://code.claude.com/docs/ko/managed-mcp.md#provide-servers-through-managed-settings) 서버, Claude Code가 [직접 가져오는](#how-connectors-reach-claude-code) claude.ai 커넥터, 기본적으로 켜져 있는 내장 서버를 위한 옵트아웃 목록입니다. Claude Code는 여기에 나열된 서버에 연결하지 않습니다. [claude.ai 커넥터 비활성화](#disable-claude-ai-connectors)에 설명된 프로젝트별 `/mcp` 토글로 claude.ai 커넥터를 비활성화하면, Claude Code는 해당 커넥터를 표시 이름(예: `claude.ai Slack`)으로 이 목록에 기록합니다.
* `enabledMcpServers`: `computer-use`처럼 기본적으로 꺼져 있는 내장 서버를 위한 옵트인 목록입니다. Claude Code는 기본적으로 꺼져 있는 서버가 여기에 나열된 경우에만 해당 서버에 연결합니다.

Claude Code는 각 서버에 대해 두 목록 중 정확히 하나만 참조하므로, 어느 목록도 다른 목록을 재정의하지 않습니다. 일반 서버를 `enabledMcpServers`에 추가하거나 기본적으로 꺼져 있는 내장 서버를 `disabledMcpServers`에 추가하면 Claude Code는 해당 항목을 무시합니다.

`disabledMcpServers`와 `enabledMcpServers`는 프로젝트의 `.mcp.json` 파일에 정의된 서버의 승인을 제어하는 [`enabledMcpjsonServers`](https://code.claude.com/docs/ko/settings-reference#enabledmcpjsonservers) 및 [`disabledMcpjsonServers`](https://code.claude.com/docs/ko/settings-reference#disabledmcpjsonservers)와 관련이 없습니다.

### MCP 클라이언트 런타임

Claude Code는 두 가지 클라이언트 런타임 중 하나를 통해 MCP 서버에 연결합니다. v1 런타임은 MCP TypeScript SDK 1.x를 기반으로 합니다. v2 런타임은 동일한 코드를 [MCP TypeScript SDK 2.0](https://ts.sdk.modelcontextprotocol.io/v2/) 위에서 실행하며, MCP 프로토콜 리비전 2026-07-28을 추가합니다. 섹션에서 v2 런타임을 명시한 경우를 제외하고, 이 페이지의 나머지 내용은 두 런타임 모두에 적용됩니다.

Claude Code는 시작할 때마다 런타임을 선택하고 종료할 때까지 유지합니다. [기능 플래그를 가져오는](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching) 세션에서는 Claude Code v2.1.232 이상에서 v2 런타임을 사용합니다.

기능 플래그를 가져오지 않는 다음 세션에서는 Claude Code v2.1.274 이상에서 기본적으로 v2 런타임을 사용합니다.

* Amazon Bedrock, Claude Platform on AWS, Google Cloud의 Agent Platform 또는 Microsoft Foundry의 세션. 단, Claude Code를 임베드하는 호스트 플랫폼이 [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/ko/env-vars)를 설정한 경우는 제외합니다
* [Claude apps gateway](https://code.claude.com/docs/ko/claude-apps-gateway)를 통해 로그인한 세션
* 예를 들어 `DISABLE_TELEMETRY`로 텔레메트리나 기능 플래그 가져오기를 끈 세션

v2에서 Claude Code는 또한 다음과 같이 동작합니다.

* HTTP, stdio, claude.ai 커넥터 서버에 최신 리비전을 지원하는지 묻고, 지원하는 서버와는 해당 리비전을 사용합니다. 여기에는 클라우드 및 [Remote Control](https://code.claude.com/docs/ko/remote-control.md) 세션의 커넥터가 포함됩니다. Claude Code는 그 외의 모든 서버에는 v1과 동일하게 연결합니다.
* 최신 리비전의 서버로부터 [열어 두는 스트림](#notification-streams-on-the-v2-runtime)을 통해 `list_changed` 알림을 받습니다.
* 최신 리비전으로 연결하는 [채널](#push-messages-with-channels) 서버를 등록하지 않습니다. 해당 리비전은 채널 메시지를 전달할 수 없기 때문입니다.
* 인가 응답에 예상치 못한 발급자가 지정된 [MCP OAuth 로그인](#authenticate-with-remote-mcp-servers)을 실패 처리합니다.
* [MCP OAuth](#authenticate-with-remote-mcp-servers) 자격 증명을 HTTPS로 제공되거나 `localhost`, `127.0.0.1`, `::1`에 있는 토큰 엔드포인트에만 전송합니다. 로컬 네트워크의 기기처럼 그 외의 위치에서 일반 `http://` 토큰 엔드포인트를 사용하는 서버는 로그인에 실패합니다. [Refusing to send credentials to non-https token endpoint](https://code.claude.com/docs/ko/errors.md#refusing-to-send-credentials-to-non-https-token-endpoint)를 참조하세요.

Anthropic은 Claude Code가 가져오는 기능 플래그로 특정 서버를 이전 프로토콜에 유지하거나 해당 스트림에서 제외할 수 있습니다. 런타임을 직접 선택하려면 [`MCP_SDK_GENERATION`](https://code.claude.com/docs/ko/env-vars)을 `v1` 또는 `v2`로 설정하세요.

Claude Code가 서버에 최신 리비전에 대해 물을지 결정하려면 [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/ko/env-vars)을 `auto` 또는 `legacy`로 설정하세요. 이 변수가 설정되지 않은 경우, 예를 들어 서버가 질문을 받고 종료된 후에는 Claude Code가 7일 동안 해당 stdio 서버에 묻지 않을 수 있습니다. 업그레이드된 서버에 더 빨리 묻도록 하려면 `auto`를 설정하세요.

### 동적 도구 업데이트

MCP 서버는 연결된 동안 제공하는 도구, 프롬프트 또는 리소스를 변경하고 `list_changed` 알림을 보낼 수 있습니다. 알림이 도착하면 다음과 같이 처리됩니다.

* **대화형 터미널 세션에서**: Claude Code는 해당 서버에서 업데이트된 목록을 가져오므로 다시 연결할 필요가 없습니다.
* **`-p` 플래그를 사용하는 [비대화형 모드](https://code.claude.com/docs/ko/headless.md)와 [Agent SDK](https://code.claude.com/docs/ko/agent-sdk/overview.md)에서**: Claude Code는 이러한 알림에 대해 도구 목록만 새로 고칩니다.

새로 고침 요청이 실패하면 Claude Code는 이후 새로 고침이 성공할 때까지 서버에서 이전에 검색한 도구, 프롬프트, 리소스를 유지합니다.

#### v2 런타임의 알림 스트림

[v2 런타임](#mcp-client-runtimes)에서 Claude Code는 최신 프로토콜 리비전의 서버로부터 열어 두는 스트림을 통해 `list_changed` 알림을 받습니다. 스트림이 닫히면 Claude Code는 다음 두 가지 제한 내에서 스트림을 다시 엽니다.

* **스트림이 10초 이내에 다시 닫히는 경우**: Claude Code는 최대 세 번까지 다시 열고, 그 후에는 해당 연결에 대해 중단합니다.
* **스트림이 10초 넘게 열려 있다가 닫히는 경우**(서버리스 호스트로의 스트림에서 흔히 발생): 한 시간 내에 다섯 번 다시 연 후에는 Claude Code가 다음 재연결까지 약 6시간을 기다립니다.

스트림이 다시 열릴 때까지는 서버에서 마지막으로 가져온 도구, 프롬프트, 리소스가 유지됩니다. 변경 사항을 더 빨리 반영하려면 `/mcp`에서 서버를 다시 연결하세요.

### 자동 재연결

Claude Code는 세션 도중 끊어진 원격 서버를 다시 연결하고, 일시적인 오류 후에는 HTTP 또는 SSE 서버의 첫 번째 연결을 재시도합니다. stdio 서버의 경우 [종료되거나 시작에 실패한 stdio 서버](#stdio-servers-that-exit-or-fail-to-start)를 참조하세요.

#### 원격 서버의 세션 중 연결 끊김

Claude Code는 먼저 끊어진 원격 서버에 최대 다섯 번까지 지수 백오프로 재연결을 시도하며, 1초 지연으로 시작하여 매번 두 배로 늘립니다.

* **대화형 세션에서**: Claude Code가 재연결하는 동안 `/mcp`는 서버를 대기 중으로 표시합니다. 다섯 번의 시도가 모두 실패하면 Claude Code는 서버를 실패로 표시하거나, 서버에 다시 인가가 필요한 경우 인증 필요로 표시합니다. 서버를 실패로 표시하면 Claude Code가 아직 재시도 중인지 알려 주는 알림이 표시됩니다.
  * `MCP server "<name>" disconnected · still retrying · open /mcp to reconnect now`: Claude Code가 최대 약 하루 동안 서버 재시도를 계속할 수 있습니다. `/mcp`에서 실패한 서버는 `retrying`으로 표시됩니다. 기다리거나 `/mcp`에서 다시 연결할 수 있습니다. 재시도를 중지하려면 `/mcp`에서 [프로젝트에 대해 서버를 비활성화](#disable-a-server-without-removing-it)하세요.
  * `MCP server "<name>" disconnected · open /mcp to reconnect`: Claude Code가 백그라운드에서 서버를 재시도하지 않습니다. `/mcp`에서 다시 연결하세요.
* **[`claude -p`](https://code.claude.com/docs/ko/headless) 실행과 [Agent SDK](https://code.claude.com/docs/ko/agent-sdk/overview.md) 세션에서**: Claude Code는 동일하게 다섯 번 시도하지만, 이를 표시할 `/mcp` 패널은 없습니다. 다섯 번 모두 실패하면 실행은 서버의 도구 없이 계속됩니다.
  * **5xx 응답이나 시간 초과 같은 일시적 오류 후**: Claude Code는 백그라운드에서 HTTP 또는 SSE 서버를 계속 재시도합니다. 재시도는 최대 약 30분, 일부 서버의 경우 약 하루 동안 지속되며, 연결되면 서버의 도구를 다시 사용할 수 있게 됩니다.

    그때까지 Agent SDK 세션은 [상태](https://code.claude.com/docs/ko/agent-sdk/mcp.md#error-handling) `failed`를 보고하며, 코드에서 [서버를 다시 연결](https://code.claude.com/docs/ko/agent-sdk/mcp.md#error-handling)할 수 있습니다. `claude -p`에서 다시 연결하려면 실행을 다시 시작하세요.
  * **서버가 [다시 로그인을 요구하는](#authenticate-with-remote-mcp-servers) 경우**: Agent SDK 세션은 서버 상태를 `needs-auth`로 보고합니다. `claude mcp list`에 서버가 표시되면 셸에서 [`claude mcp login <name>`](#authenticate-from-the-command-line)으로 로그인하세요. 그런 다음 실행을 다시 시작하거나 Agent SDK 코드에서 [서버를 다시 연결](https://code.claude.com/docs/ko/agent-sdk/mcp.md#error-handling)하세요.

#### 첫 번째 연결 실패

HTTP 또는 SSE 서버의 첫 번째 연결이 5xx 응답, 연결 거부, 시간 초과 같은 일시적 오류로 실패하면 Claude Code는 최대 세 번 재시도합니다. 그래도 연결이 실패하면 Claude Code는 서버를 실패로 표시합니다.

다음 경우에는 이러한 재시도가 적용되지 않습니다.

* stdio 서버의 첫 번째 연결. 다시 시도하려면 [종료되거나 시작에 실패한 stdio 서버](#stdio-servers-that-exit-or-fail-to-start)를 참조하세요
* WebSocket 서버의 첫 번째 연결. 대화형 터미널 세션에서 다시 시도하려면 `/mcp`의 서버 메뉴에서 **Reconnect**를 선택하세요
* 인증 또는 not-found 오류. 해결하려면 구성 변경이 필요하기 때문입니다. [`headersHelper`](#use-dynamic-headers-for-custom-authentication)가 서버의 `Authorization` 헤더의 유일한 소스인 경우에는 Claude Code가 인증 오류도 재시도합니다. 각 시도마다 헬퍼를 다시 실행하여 새 자격 증명을 가져올 수 있기 때문입니다

#### 종료되거나 시작에 실패한 stdio 서버

stdio 서버를 다시 시작하려면 서버에 일어난 일에 해당하는 열을 읽으세요. 행은 Claude Code를 실행하는 방식, 즉 대화형 세션, `claude -p` 실행 또는 Agent SDK 세션에 따라 찾으세요.

| Claude Code 실행 방식 | 세션 도중 서버 프로세스가 종료됨 | 서버의 첫 번째 연결이 실패함 |
| - | - | - |
| 대화형 세션 | Claude Code가 서버를 실패로 표시합니다. 다시 시작하려면 `/mcp`의 서버 메뉴에서 **Reconnect**를 선택하세요 | Claude Code가 서버를 실패로 표시합니다. 다시 시작하려면 `/mcp`의 서버 메뉴에서 **Reconnect**를 선택하세요 |
| `claude -p` 실행 | Claude가 다음에 서버의 도구 중 하나를 호출할 때 Claude Code가 서버를 다시 시작하며, 서버가 연결되면 호출이 실행됩니다 | 실행은 서버의 도구 없이 계속됩니다. Claude Code가 연결을 다시 시도하게 하려면 실행을 다시 시작하세요. 플러그인이 서버를 제공하는 경우 새 실행은 실패 후 15분 동안 연결을 건너뛰므로, 먼저 그만큼 기다리거나 [더 빨리 재시도](https://code.claude.com/docs/ko/errors.md#skipping-connection-recent-failure-cached)하세요 |
| Agent SDK 세션 | Claude가 다음에 서버의 도구 중 하나를 호출할 때 Claude Code가 서버를 다시 시작하며, 서버가 연결되면 호출이 실행됩니다 | 세션은 서버의 도구 없이 계속됩니다. 코드에서 [서버를 다시 연결](https://code.claude.com/docs/ko/agent-sdk/mcp.md#error-handling)할 수 있습니다 |

#### 디스커버리 요청 실패

서버가 연결된 후 Claude Code는 `tools/list`, `prompts/list`, `resources/list` 같은 기능 디스커버리 요청을 서버에 보냅니다. 일시적인 네트워크 또는 서버 오류가 발생하면 Claude Code는 짧은 백오프로 이러한 요청을 최대 세 번 재시도합니다. 인증 오류, 4xx 응답 또는 요청 시간 초과는 재시도하지 않습니다.

#### 실패한 서버를 직접 재시도

실패했거나 인증이 필요한 모든 서버를 재시도하려면 대화형 터미널 세션의 Claude Code 프롬프트에서 `/mcp reconnect all`을 실행하세요. 이 기능에는 Claude Code v2.1.284 이상이 필요합니다. 이전 버전은 `MCP server "all" not found`를 출력합니다.

#### Claude가 서버 실패를 알게 되는 방법

연결에 실패한 구성된 서버에 대해 Claude Code가 Claude에 알리는지 여부는 기본적으로 켜져 있는 [도구 검색](#scale-with-mcp-tool-search)에 따라 다릅니다.

* 도구 검색을 사용하면 Claude Code는 어떤 서버가 실패했는지와 그 연결 오류를 Claude에 알리므로, Claude는 응답에서 연결 실패를 보고합니다. Claude Code는 일치하는 도구를 찾지 못한 `ToolSearch` 결과에도 같은 정보를 포함합니다.
* [도구 검색이 없는 구성](#configure-tool-search)에서는 Claude Code가 실패한 서버 연결을 Claude에 보고하지 않습니다.

### 채널로 메시지 푸시

MCP 서버는 세션에 직접 메시지를 푸시하여 Claude가 CI 결과, 모니터링 알림, 채팅 메시지 같은 외부 이벤트에 반응하도록 할 수도 있습니다. 이를 활성화하려면 서버가 `claude/channel` 기능을 선언하고, 시작 시 `--channels` 플래그로 해당 서버를 옵트인해야 합니다. 공식 지원 채널을 사용하려면 [채널](https://code.claude.com/docs/ko/channels.md)을, 직접 만들려면 [채널 레퍼런스](https://code.claude.com/docs/ko/channels-reference.md)를 참조하세요.

[v2 런타임](#mcp-client-runtimes)에서 MCP 프로토콜 리비전 2026-07-28을 협상하는 채널 서버는 채널 메시지를 전달할 수 없으므로, Claude Code는 이를 채널로 등록하지 않습니다. 해당 리비전을 지원하지 않는 채널 서버는 이전 핸드셰이크로 연결되어 이전과 같이 등록됩니다.

Claude Code는 기본적으로 stdio 서버에 해당 리비전을 요청합니다. stdio 채널 서버를 이전 핸드셰이크로 유지하려면 [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/ko/env-vars)을 `legacy`로 설정하세요. 이렇게 하면 모든 서버가 이전 핸드셰이크를 사용합니다.

> [!TIP]
>
> 팁:
>
> * `-s` 또는 `--scope` 플래그로 구성이 저장되는 위치를 지정합니다.
>   * `local`(기본값): 현재 프로젝트에서 본인만 사용할 수 있습니다
>   * `project`: `.mcp.json` 파일을 통해 프로젝트의 모든 사람과 공유됩니다
>   * `user`: 모든 프로젝트에서 본인이 사용할 수 있습니다
> * `-e` 또는 `--env` 플래그로 환경 변수를 설정합니다(예: `-e KEY=value`)
> * `--transport`와 `--header` 플래그는 `-t`와 `-H` 축약형도 허용합니다
> * `MCP_TIMEOUT` 환경 변수로 MCP 서버 시작 타임아웃을 구성합니다(예: `MCP_TIMEOUT=10000 claude`는 10초 타임아웃을 설정합니다)
> * 해당 서버의 `.mcp.json` 항목에 밀리초 단위의 `timeout` 필드를 추가하여 서버별 도구 실행 타임아웃을 설정합니다(예: 10분의 경우 `"timeout": 600000`). 이 값은 해당 서버에 대해서만 `MCP_TOOL_TIMEOUT` 환경 변수를 재정의합니다
> * 도구 출력 크기 제한은 [MCP 출력 제한 및 경고](#mcp-output-limits-and-warnings)를 참조하세요
> * OAuth 2.0 인증이 필요한 원격 서버에 인증하려면 `/mcp`를 사용하세요

### MCP 도구 호출의 시간 제한

MCP 도구 호출이 실행될 수 있는 시간을 제한하려면 다음을 사용합니다.

* **서버별**: 해당 서버의 구성 항목에 밀리초 단위의 `timeout` 필드를 추가합니다
* **모든 서버**: [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/ko/env-vars)을 설정합니다

서버별 `timeout`은 도구 호출당 엄격한 실제 경과 시간 제한이며, 서버의 진행 알림으로 연장되지 않습니다. 1000 미만의 값은 무시되고 `MCP_TOOL_TIMEOUT`으로, 또는 해당 변수가 설정되지 않은 경우 기본값인 약 28시간으로 폴백합니다. HTTP, SSE 또는 [claude.ai 커넥터](https://code.claude.com/docs/ko/mcp.md#use-mcp-servers-from-claude-ai) 서버에는 각 요청이 서버의 첫 번째 응답 바이트를 받을 때까지를 다루는 두 번째 요청별 타이머도 있습니다. Claude Code는 이 타이머를 60초, 서버에 적용되는 도구 타임아웃, `MCP_TIMEOUT` 세 값 중 가장 큰 값으로 설정합니다. 설정되지 않은 `MCP_TOOL_TIMEOUT`의 28시간 기본값은 이 비교에 포함되지 않으며, 60초 미만의 값은 타이머를 단축하지 않습니다. Stdio 및 WebSocket 서버에는 요청별 타이머가 없습니다.

1000 이상의 서버별 `timeout`은 아래에 설명된 유휴 타임아웃의 하한 역할도 합니다. Claude Code는 서버별 `timeout`보다 빨리 유휴 상태를 이유로 해당 서버의 도구 호출을 중단하지 않습니다.

유휴 시간 동안 응답도 진행 알림도 보내지 않는 MCP 서버에 대한 도구 호출은 실제 경과 시간 제한을 기다리지 않고 오류와 함께 중단됩니다. 유휴 타임아웃은 IDE 서버와 SDK 인프로세스 서버를 제외한 모든 서버 유형에 적용됩니다. 유휴 시간은 HTTP, SSE, WebSocket, [claude.ai 커넥터](#use-mcp-servers-from-claude-ai) 서버의 경우 기본 5분, stdio 서버의 경우 기본 30분입니다.

유휴 시간을 변경하려면 [`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`](https://code.claude.com/docs/ko/env-vars) 환경 변수를 밀리초 단위로 설정하고, 확인을 비활성화하려면 `0`으로 설정하세요.

이러한 타임아웃은 호출이 실행될 수 있는 시간을 제한하지만, 호출이 세션을 차단하는 시간을 항상 제한하는 것은 아닙니다. 2분을 넘어 실행되는 기본 대화의 호출은 먼저 백그라운드 작업으로 이동합니다. [긴 도구 호출의 자동 백그라운드 전환](#automatic-backgrounding-of-long-tool-calls)을 참조하세요.

### 긴 도구 호출의 자동 백그라운드 전환

[`/tasks`](https://code.claude.com/docs/ko/commands#all-commands)의 백그라운드 호출 세부 정보 보기에 종료 후에도 호출이 계속 실행된다고 표시되면 [서버에서 실행되는 MCP 작업](#mcp-tasks-that-run-on-the-server)을 참조하세요.

2분이 지난 후에도 여전히 실행 중인 기본 대화의 MCP 도구 호출은 세션을 차단하는 대신 백그라운드 작업으로 이동합니다. Claude는 즉시 작업 ID를 받고 작업을 계속하며, 호출이 완료되면 결과가 작업 알림으로 도착합니다.

작업은 [`/tasks`](https://code.claude.com/docs/ko/commands#all-commands)에 표시되며 여기서 중지할 수도 있습니다. 작업은 세션을 종료하면 유지되지 않습니다. 작업 항목에는 서버가 보고한 최신 진행 상황이 표시됩니다. 작업을 중지하면 Claude Code는 호출을 취소하고 결과가 오지 않을 것임을 Claude에 알립니다. 중지한다고 해서 서버가 중지된다는 보장은 없습니다. 서버가 이미 작업의 일부를 수행했거나 여전히 작업을 완료할 수 있습니다.

호출이 백그라운드에서 실행되는 동안에도 호출별 제한이 계속 적용됩니다. 즉, 서버별 `timeout` 또는 [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/ko/env-vars)으로 설정된 실제 경과 시간 제한과 [`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`](https://code.claude.com/docs/ko/env-vars)으로 설정된 유휴 타임아웃이 적용됩니다.

자동 백그라운드 전환을 변경하거나 끄려면 다음을 사용합니다.

* 임계값을 변경하려면 [`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/ko/env-vars) 환경 변수를 밀리초 단위로 설정하고, 자동 백그라운드 전환을 끄려면 `0`으로 설정합니다. `0`으로 설정하면 대화형 터미널 세션에서 Claude가 [MCP 작업도 기다립니다](#make-claude-wait-for-the-result-of-an-mcp-task)
* 자동 백그라운드 전환과 [백그라운드 명령](https://code.claude.com/docs/ko/tools-reference.md#background-commands)을 끄려면 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/ko/env-vars)를 `1`로 설정합니다

일부 호출은 백그라운드로 이동하지 않습니다.

* [서브에이전트](https://code.claude.com/docs/ko/sub-agents.md)의 호출. 단, [클라우드의 MCP 작업](#mcp-tasks-in-the-cloud)은 제외합니다
* IDE 서버에 대한 호출
* [비대화형 모드](https://code.claude.com/docs/ko/headless.md)의 호출. 단, `CLAUDE_AUTO_BACKGROUND_TASKS`가 `1`로 설정된 경우는 제외합니다. 일회성 실행은 결과가 도착하기 전에 끝날 수 있기 때문입니다

열린 [elicitation 대화상자](#respond-to-mcp-elicitation-requests)를 기다리는 호출은 대화상자가 열려 있는 동안 백그라운드로 전환되지 않습니다. 서버가 느린 것이 아니라 사용자 입력을 기다리며 차단된 상태이므로, Claude Code는 대화상자가 닫힐 때까지 이동을 연기합니다.

### 서버에서 실행되는 MCP 작업

MCP 작업은 보고서 내보내기나 빌드처럼 MCP 서버가 [MCP tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview)을 사용하여 직접 실행하는 긴 작업입니다. 기본 대화에서 Claude의 도구 호출은 서버가 작업을 수락하면 반환되므로, [Claude를 기다리게 하지](#make-claude-wait-for-the-result-of-an-mcp-task) 않는 한 Claude는 계속 작업합니다. 작업이 끝나면 트랜스크립트에 그 사실이 표시되고 Claude가 결과를 받습니다. Claude에게 결과를 요청하세요.

그동안 푸터에 `1 MCP task` 같은 개수가 표시되며, Claude Code는 서버에 작업 상태를 확인하여 작업을 추적합니다. 원격 서버의 작업은 종료 후에도 계속 실행됩니다. 다시 추적하려면 [같은 세션을 재개](#exit-clear-or-resume-while-an-mcp-task-runs)하세요.

> [!NOTE]
>
> MCP 작업에는 Claude Code v2.1.304 이상이 필요합니다. 작업을 사용할 수 있는 세션과 서버는 [호출이 MCP 작업이 되기 위한 조건](#requirements-for-mcp-tasks)에 나열되어 있습니다.

#### MCP 작업 중지 또는 결과 받기

실행 중인 작업을 중지하려면 [`/tasks`](https://code.claude.com/docs/ko/commands#all-commands)에서 작업을 선택하고 `x`를 누르거나 Claude에게 요청하세요. Claude Code는 작업 추적을 중지하고 서버에 취소를 요청하지만, 서버가 여전히 작업을 완료할 수 있습니다. 취소 요청이 전송될 수 있도록 연결이 끊긴 서버는 먼저 `/mcp`에서 다시 연결하세요. Claude Code는 중지된 작업을 다시 추적할 수 없습니다. `Esc`를 눌러도 백그라운드 작업은 중지되지 않습니다.

작업이 끝나면 트랜스크립트에 다음과 같은 줄이 표시됩니다.

```text theme={null}
MCP task <server task id> (<server>/<tool>) completed.
```

결과는 트랜스크립트가 아니라 Claude에게 전달되므로 Claude에게 결과를 요청하세요. 결과가 도착했을 때 Claude가 유휴 상태이면 Claude는 요청 없이 결과 처리를 시작합니다. 터미널 세션에서 [서브에이전트의 호출](#requirements-for-mcp-tasks)이 작업이 되면 서브에이전트는 결과를 기다립니다.

#### MCP 작업의 질문에 답변

실행 중인 작업은 [elicitation 대화상자](#respond-to-mcp-elicitation-requests)를 열어 입력을 요청할 수 있습니다. `/tasks`가 열려 있는 동안에는 대화상자가 숨겨지므로, 답변하려면 `/tasks`를 닫으세요. 거절도 서버에 대한 답변이며, 서버가 작업을 계속할지 결정합니다.

Claude가 [결과를 기다리도록](#make-claude-wait-for-the-result-of-an-mcp-task) 설정한 경우가 아니라면 대화상자에서 `Esc`를 눌러 나중에 답변할 수 있습니다. 질문을 다시 열려면 `/tasks`를 실행하고 작업의 세부 정보를 연 다음 `Enter`를 누르세요. 나중에 답변하려면 Claude Code v2.1.324 이상이 필요합니다.

대화형 터미널 세션 외부에서는 일부 세션이 작업을 취소하므로 답변할 수 있는지 확인하세요.

* **[`claude -p`](https://code.claude.com/docs/ko/headless) 실행과 Agent SDK 세션**: Claude Code는 [`Elicitation` 훅](https://code.claude.com/docs/ko/hooks#elicitation)을 실행하거나 Agent SDK의 `onElicitation` 콜백을 호출하지 않고 서버에 작업 취소를 요청합니다
* **VS Code 및 로컬 데스크톱 앱 세션**: [VS Code와 데스크톱 앱의 MCP 작업](#mcp-tasks-in-vs-code-and-desktop)을 참조하세요
* **클라우드 세션과 claude.ai 채팅**: [클라우드에서 MCP 작업의 질문에 답변](#mcp-task-questions-in-the-cloud)을 참조하세요

#### MCP 작업 실행 중 종료, 지우기 또는 재개

원격 서버의 작업은 종료 후에도 계속 실행됩니다. stdio 서버의 프로세스는 `/tasks`에 서버의 작업이 계속 실행된다고 표시되더라도 Claude Code가 종료되면 중지됩니다. 해당 서버의 문서에서 작업이 프로세스보다 오래 지속된다고 명시하지 않는 한, 먼저 해당 작업이 완료되도록 하거나 `/tasks`에서 중지하세요.

| 상황 | 작업에 일어나는 일 | 할 수 있는 조치 |
| - | - | - |
| `/clear` 또는 `/branch`를 실행하거나 다른 세션을 `/resume`하는 경우 | Claude Code가 열려 있는 동안 결과는 현재 대화에 도착합니다 | 종료한 후에는 작업이 시작된 세션을 `claude --resume`으로 재개하세요 |
| Claude Code를 종료하는 경우 | 종료 대화상자에서 `The following will stop when you exit:` 아래에 작업이 나열되더라도, 어떤 종료 옵션도 원격 서버의 작업을 취소하지 않습니다 | 먼저 `/tasks`에서 중지하거나, 나중에 같은 세션을 재개하세요 |
| `claude --resume`, `claude --continue` 또는 `/resume`으로 작업의 세션에 대화형으로 돌아가는 경우 | 서버가 연결되면 Claude Code가 작업을 다시 추적하며, 그동안 작업이 완료되었고 서버가 아직 작업을 알고 있다면 Claude가 결과를 받습니다 | 서버의 이름과 연결 설정을 변경하지 마세요 |
| 일회성 `claude -p "<prompt>"` 실행에서 `--resume` 또는 `--continue`로 작업의 세션을 재개하는 경우 | 해당 실행은 작업을 추적하지 않습니다 | 대화형으로 또는 `--input-format stream-json`으로 재개하세요 |
| 새 세션을 시작하거나 `--fork-session`을 사용하는 경우 | 새 세션은 작업을 추적하지 않습니다 | 작업을 시작한 세션을 재개하세요 |

#### 호출이 MCP 작업이 되기 위한 조건

클라우드의 경우 [클라우드 세션과 claude.ai 채팅의 MCP 작업](#mcp-tasks-in-the-cloud)을 참조하세요. 그 외의 환경에서는 도구 호출이 다음 조건을 모두 충족할 때만 MCP 작업이 됩니다.

* 서버가 작업을 지원합니다
* 서버가 [프로토콜 리비전 2026-07-28](#mcp-client-runtimes)로 연결된 HTTP, stdio 또는 claude.ai 커넥터 서버입니다. [`MCP_SDK_GENERATION=v1` 또는 `MCP_PROTOCOL_NEGOTIATION=legacy`](https://code.claude.com/docs/ko/env-vars)를 설정하면 이 조건을 충족하지 않습니다
* Anthropic이 해당 유형의 세션에 MCP 작업을 켰습니다.
  * 터미널 CLI 세션, [Agent SDK](https://code.claude.com/docs/ko/agent-sdk/overview.md) 세션, [GitHub Actions](https://code.claude.com/docs/ko/github-actions.md) 실행은 v2.1.304 이상에서 MCP 작업을 사용할 수 있습니다
  * VS Code 확장과 데스크톱 앱의 로컬 세션은 [VS Code와 데스크톱 앱의 MCP 작업](#mcp-tasks-in-vs-code-and-desktop)을 참조하세요
* [기능 플래그 가져오기가 꺼져 있는](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching) 경우(예: Amazon Bedrock이나 텔레메트리를 끈 경우), Claude Code v2.1.317 이상의 대화형 터미널 세션이 필요합니다
* 호출이 다음 중 하나에서 발생합니다.
  * 기본 대화
  * 기본 대화가 시작한 [서브에이전트](https://code.claude.com/docs/ko/sub-agents.md) 중 [분기](https://code.claude.com/docs/ko/sub-agents.md#fork-the-current-conversation)가 아닌 서브에이전트로, [기능 플래그를 가져오는](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching) 대화형 터미널 세션의 v2.1.331 이상이어야 합니다. 서버는 [서브에이전트 자체 파일에 정의된](https://code.claude.com/docs/ko/sub-agents.md#scope-mcp-servers-to-a-subagent) 서버일 수 없습니다
* 세션이 대화형이거나, [Agent SDK](https://code.claude.com/docs/ko/agent-sdk/overview.md) 세션 또는 `--input-format stream-json`을 읽는 `claude -p` 실행이 다음을 충족합니다.
  * [`CLAUDE_AUTO_BACKGROUND_TASKS`](https://code.claude.com/docs/ko/env-vars)가 `1`
  * `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`가 `1`이 아님
  * `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`가 `0`이 아님

그 외의 호출은 일반 도구 호출이며, 그중 어떤 호출이 백그라운드로 이동하는지는 [긴 도구 호출의 자동 백그라운드 전환](#automatic-backgrounding-of-long-tool-calls)에서 설명합니다.

입력이 닫힌 후에는 실행이 [MCP 작업을 기다리지 않으므로](https://code.claude.com/docs/ko/headless.md#mcp-work-when-a-non-interactive-run-ends), Agent SDK 또는 stream-json 세션의 입력을 열어 두세요. 일회성 `claude -p "<prompt>"` 실행에서는 MCP 작업을 사용할 수 없습니다.

#### VS Code와 데스크톱 앱의 MCP 작업

MCP 작업은 [VS Code 확장](https://code.claude.com/docs/ko/vs-code.md)과 로컬 [데스크톱 앱](https://code.claude.com/docs/ko/desktop.md) 세션에서 작동할 수 있습니다. 둘 다 Claude Code v2.1.331 이상과 [기능 플래그를 가져오는](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching) 세션이 필요합니다.

다음 경우에는 터미널 세션을 사용하세요.

* **데스크톱 앱의 claude.ai 커넥터**: 로컬 세션에서는 작업을 사용할 수 없습니다
* **`claude_desktop_config.json`의 서버**: 이 역시 작업을 사용할 수 없으므로 먼저 [CLI에 추가](#installing-mcp-servers)하세요
* **질문하는 작업**: 두 앱 모두 작업의 질문을 표시하지 않으며, [`Elicitation` 훅](https://code.claude.com/docs/ko/hooks#elicitation)이 요청을 수락하지 않는 한 Claude Code는 서버에 작업 취소를 요청합니다

서버가 작업을 수락하면 VS Code의 [`/tasks`](https://code.claude.com/docs/ko/vs-code#monitor-background-processes) 또는 데스크톱 앱의 [**Background tasks** 창](https://code.claude.com/docs/ko/desktop.md#watch-background-tasks)에서 작업을 확인하거나 중지할 수 있습니다. Claude가 호출을 기다리는 동안 행이 나타나지 않거나 도구가 실패하면 다음 원인을 확인하세요.

* **`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`가 `0`이거나 `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`가 `1`인 경우**: 예를 들어 [`settings.json`](https://code.claude.com/docs/ko/settings)의 `env`에서 해당 설정을 제거하고 새 세션을 시작하세요
* **v2.1.331 이전의 Claude Code**: [VS Code](https://code.claude.com/docs/ko/vs-code.md#install-the-extension) 또는 [데스크톱 앱](https://code.claude.com/docs/ko/desktop.md#claude-code-version-in-the-code-tab)에서 버전을 확인한 다음 확장이나 앱을 업데이트하고 새 세션을 시작하세요. 최신 업데이트에도 여전히 이전 버전이 포함되어 있다면, 업데이트로 v2.1.331 이상이 제공될 때까지 터미널 세션을 사용하세요.
* **업데이트 후 첫 세션**: MCP 작업이 [해당 세션에서 누락될 수 있으므로](https://code.claude.com/docs/ko/env-vars.md#first-session-after-an-install-or-upgrade) 다른 세션을 시작하세요

이러한 확인 후에도 호출이 작업이 되지 않으면 터미널 세션을 사용하세요. 터미널 세션에서도 작업이 되지 않으면 [호출이 MCP 작업이 되기 위한 조건](#requirements-for-mcp-tasks)을 참조하세요.

#### 클라우드 세션과 claude.ai 채팅의 MCP 작업

MCP 작업은 [프로토콜 리비전 2026-07-28](#mcp-client-runtimes)에서 작업을 지원하는 [claude.ai 커넥터](#use-mcp-servers-from-claude-ai)와 함께 클라우드에서 작동합니다. 도구 호출은 다음 위치에서 작업이 될 수 있습니다.

* Anthropic 호스팅 환경에서 직접 시작한 [클라우드 세션](https://code.claude.com/docs/ko/claude-code-on-the-web.md)
* Pro, Max, Ultra, Team 플랜의 [통합 Claude 환경](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)에서의 새 채팅

기존의 모든 채팅에서 작업을 사용할 수 있는 것은 아닙니다. 이러한 플랜의 기존 채팅에서 작업으로만 작동하는 도구가 실패하면 새 채팅을 시도하세요.

다음의 다른 위치에서는 일부 계정만 MCP 작업을 사용할 수 있습니다.

* Free 및 Enterprise 플랜의 통합 Claude 환경에서의 새 채팅
* 통합 환경이 없는 계정에서 메시지 상자에 **Chat** 또는 **Cowork** 선택지가 제공되는 **Cowork** 옵션
* 채팅이나 Cowork에서 [예약하는 반복 작업](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork)

설정에서 계정의 MCP 작업을 켤 수는 없습니다. 이러한 위치에서 작업으로만 작동하는 도구가 실패하면 유료 플랜의 터미널 세션에서 실행하세요.

클라우드 세션에서는 `.mcp.json`이나 플러그인의 서버가 작업을 사용할 수 없으므로, 작업으로만 작동하는 도구는 서버의 오류를 반환합니다. 대신 원격 서버를 커넥터로 추가하세요.

다음과 같은 경우에는 호출이 작업 없이 실행될 것으로 예상하고, 작업이 필요한 도구는 터미널 세션에서 실행하세요.

* [프로젝트](https://code.claude.com/docs/ko/claude-projects.md) 스레드
* 시크릿 채팅
* Claude Code의 [클라우드 예약 작업](https://code.claude.com/docs/ko/routines.md)

작업을 사용할 수 있는 클라우드 세션과 채팅에서는 [서브에이전트](https://code.claude.com/docs/ko/sub-agents.md)의 호출도 작업이 될 수 있습니다. 이를 위해서는 기본 대화가 시작했고 [분기](https://code.claude.com/docs/ko/sub-agents.md#fork-the-current-conversation)가 아닌 서브에이전트여야 합니다. 작업이 2분 이내에 끝나면 서브에이전트가 결과를 받습니다. 더 긴 작업의 경우 Claude가 기본 대화에서 결과를 받게 됩니다.

#### 클라우드에서 MCP 작업의 질문에 답변

클라우드 세션이나 채팅에서 작업이 질문하면 권한 프롬프트에서 **Allow**를 선택한 다음 열리는 양식에서 답변하세요. 프롬프트가 거부되거나 답변하기 전에 양식이 닫히면 작업은 계속 기다리므로, Claude에게 질문을 다시 표시해 달라고 요청하세요.

**Cowork** 옵션이나 예약한 반복 작업에서는 답변할 수 없습니다. 그곳이나 다른 세션 또는 채팅에서 질문으로 인해 작업이 취소되었다고 Claude가 보고하면, 대화형 터미널 세션에서 작업을 다시 시작하세요.

#### 클라우드에서 MCP 작업 확인 또는 중지

실행 중인 MCP 작업을 확인하거나 중지하려면 작업을 시작한 클라우드 세션이나 claude.ai 채팅에서 Claude에게 요청하세요(예: `stop the export task`). 컴퓨터의 claude.ai 채팅에서는 작업을 시작한 도구 호출 위에 마우스를 올리고 **Stop**이 나타나면 선택할 수도 있습니다.

두 가지 방식 중 어떤 방식으로 중지하더라도 서버가 여전히 작업을 완료할 수 있으므로, 이후 Claude에게 작업을 확인하도록 요청하세요. 작업이 여전히 실행 중이라면 서버의 다른 도구나 작업을 실행하는 서비스에서 취소 방법을 찾으세요.

#### 클라우드에서 MCP 작업의 결과 받기

클라우드 세션이나 채팅에서 작업의 결과가 도착하지 않았다면 메시지를 보내 Claude Code가 작업을 다시 확인하도록 하세요. 작업이 실행되는 동안 자리를 비워도 됩니다. 작업이 완료되거나 실패하면 비활성으로 중지된 세션에서도 Claude가 보통 요청 없이 결과를 받습니다.

Claude가 작업에 대해 다음 문제 중 하나를 보고하면 보고 내용에 맞는 조치를 취하세요.

* **작업이 질문을 했기 때문에 취소됨**: 해당 세션이나 채팅에서는 [답변할 수 없으므로](#mcp-task-questions-in-the-cloud) 대화형 터미널 세션에서 작업을 다시 시작하세요
* **상태 확인 실패 후 추적이 중지됨**: 작업이 여전히 실행 중일 수 있으므로 Claude에게 다시 확인하도록 요청하세요. 결과가 나오지 않으면 Claude에게 서버의 다른 도구로 결과를 찾도록 요청하세요
* **서버가 더 이상 작업을 알지 못함**: 결과가 손실되었을 수 있으므로, 작업을 다시 실행하기 전에 Claude에게 서버의 다른 도구로 결과를 찾도록 요청하세요
* **작업이 7일 추적 제한에 도달함**: 작업이 여전히 실행 중일 수 있습니다. 클라우드 세션에서는 Claude에게 다시 확인하도록 요청하세요. 채팅에서는 Claude에게 서버의 다른 도구로 결과를 찾도록 요청하세요

#### MCP 작업의 상태 메시지

작업의 `/tasks` 항목이나 마지막 트랜스크립트 줄에 표시되는 다음 메시지는 Claude Code가 서버나 작업에 접근할 수 없음을 의미합니다. `/tasks`에 이러한 메시지가 표시되는 동안에도 작업은 여전히 실행 중일 수 있습니다. Claude Code는 작업을 그대로 두고 계속 확인합니다. `300s` 및 구성 관련 메시지는 연결이 복구된 후에도 항목에 남아 있습니다.

| 메시지 | 발생하는 상황 | 할 수 있는 조치 |
| - | - | - |
| `reconnecting…` | 재개 이후 서버가 응답하지 않았거나, 상태 확인에 응답이 없습니다 | 계속 표시되면 `/mcp`에서 다시 연결하세요 |
| `needs a sign-in to <server>` | 서버가 상태 확인을 거부했습니다 | `/mcp`에서 로그인하세요 |
| `status requests come back with errors; retrying…` | 서버 또는 그 앞의 프록시가 상태 확인에 오류로 응답합니다 | Claude Code가 재시도하는 동안 기다리세요 |
| `server '<name>' did not reconnect within 300s` | 예를 들어 연결이 끊겼거나 서버가 비활성화되어 5분 동안 응답된 확인이 없습니다 | `/mcp`에서 다시 연결하세요 |
| `server '<name>' asked for a sign-in, and none was accepted within 300s` | 5분이 지나도 서버가 여전히 로그인을 요구합니다 | `/mcp`에서 로그인하세요 |
| `status requests to server '<name>' came back with errors, and none succeeded in 300s` | 5분 동안 오류 응답이 계속되었습니다 | 서버 자체의 상태나 로그를 확인하세요 |
| `server '<name>' is not configured in this session; the task may still be running on it` | 세션에 해당 이름의 서버가 없습니다. 예를 들어 서버가 제거되었거나, 이름이 변경되었거나, `--mcp-config`에서 누락되었거나, claude.ai 커넥터가 아직 로드 중인 경우입니다 | 같은 이름으로 서버를 복원한 다음 세션을 다시 재개하세요. 로드 중인 커넥터의 경우 아무것도 할 필요가 없습니다. 커넥터가 나타나면 Claude Code가 작업을 추적합니다 |
| `server '<name>' was reconfigured to a different transport since this task was created`로 시작하는 메시지 | 해당 이름의 서버가 있지만 URL, command, args, env, headers, timeout 같은 연결 설정이 작업 시작 이후 변경되었습니다 | 이전 설정을 복원한 다음 세션을 다시 재개하세요 |
| `the server rejected this task's id; asking again…` | 서버가 작업 ID를 모른다고 응답합니다. Claude Code는 최대 5분 동안 계속 묻습니다 | 기다리세요. 서버가 ID를 다시 인식하면 메시지가 사라지고, 그렇지 않으면 `outcome unknown.` 줄이 이어집니다 |
| `outcome unknown.`으로 끝나는 트랜스크립트 줄(그중 한 형태는 `expired on the server: outcome unknown.`) | 서버가 ID를 거부했거나 다른 영구 오류로 거부하여 Claude Code가 작업 추적을 중지했습니다 | 두 번째 호출은 작업을 반복할 수 있습니다. 도구를 다시 호출하기 전에, 예를 들어 Claude에게 서버의 다른 도구를 사용하도록 요청하여 서버에서 어떤 작업이 수행되었는지 확인하세요 |

#### MCP 작업의 시간 제한

[클라우드 세션과 claude.ai 채팅](#mcp-task-results-in-the-cloud) 외부에서는 백그라운드 작업에 기본적으로 Claude Code 시간 제한이 없습니다. 실제 경과 시간 제한과 유휴 타임아웃을 포함한 [도구 호출 시간 제한](#time-limits-on-mcp-tool-calls)은 서버가 작업으로 호출에 응답할 때까지 적용됩니다. [Claude를 기다리게 하면](#make-claude-wait-for-the-result-of-an-mcp-task) 이러한 제한이 작업 전체에 적용됩니다. 응답된 상태 확인은 유휴 타임아웃에 대한 활동으로 간주됩니다.

#### Claude가 MCP 작업의 결과를 기다리게 하기

대화형 터미널 세션에서 Claude가 작업의 결과를 기다리게 하려면 두 환경 변수 중 하나를 설정합니다. 예를 들어 [`settings.json`](https://code.claude.com/docs/ko/settings)의 `env` 블록에서 설정할 수 있습니다.

* **[`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/ko/env-vars)를 `0`으로 설정**: Claude가 모든 MCP 도구 호출이 끝날 때까지 기다립니다
* **[`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`](https://code.claude.com/docs/ko/env-vars)를 `1`로 설정**: Claude가 작업의 결과를 기다립니다. [자동 백그라운드 전환](#automatic-backgrounding-of-long-tool-calls)이 켜져 있는 동안에는 기본적으로 2분 후에 호출을 백그라운드로 옮기므로, 짧은 작업은 그 자리에서 끝나고 긴 작업은 사용자를 막지 않습니다. 옮겨진 호출은 MCP 작업이 아닌 일반 백그라운드 호출입니다. 세션을 종료하면 유지되지 않습니다

Claude가 기다리는 동안 `Esc`를 누르거나 [실제 경과 시간 제한 또는 유휴 타임아웃](#time-limits-on-mcp-tasks)에 도달하면 호출이 종료되고, Claude Code는 서버에 작업 취소를 요청합니다.

`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`를 `1`로 설정하거나 [bare 모드](https://code.claude.com/docs/ko/headless.md#start-faster-with-bare-mode)로 시작하는 것만으로는 Claude가 MCP 작업을 기다리지 않습니다. 다음 예시는 `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`를 `0`으로 설정하므로 Claude가 모든 MCP 도구 호출을 기다립니다.

```json settings.json theme={null}
{
  "env": {
    "CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS": "0"
  }
}
```

### 서버 작성자를 위한 MCP 작업

MCP 서버를 만드는 경우, 오래 실행되는 `tools/call`에 작업으로 응답할 수 있습니다. 보내는 메시지는 [MCP 작업 확장](https://modelcontextprotocol.io/extensions/tasks/overview)에서 정의합니다. [프로토콜 개정판 2026-07-28](#mcp-client-runtimes) 연결에서는 각 요청이 `params._meta["io.modelcontextprotocol/clientCapabilities"]`에 Claude Code의 클라이언트 기능을 담고 있으며, `extensions` 아래에 `"io.modelcontextprotocol/tasks": {}`가 포함됩니다. [작업이 될 수 없는](#requirements-for-mcp-tasks) `tools/call` 요청에는 이 확장이 포함되지 않습니다.

#### 작업으로 호출에 응답하기

요청에 확장이 포함된 경우에만 작업으로 응답해야 합니다. 그렇지 않으면 호출이 `Unsupported result type 'task' for tools/call` 도구 오류와 함께 실패합니다. 응답에 `taskId`가 없거나 유효한 `status`가 없는 경우에도 호출이 같은 방식으로 실패합니다. 작업 객체는 `tools/call` 응답의 JSON-RPC `result`이며, `content` 배열이 필요하지 않고, 여기서는 선택 사항인 `statusMessage`와 `pollIntervalMs`를 포함합니다.

```json theme={null}
{
  "resultType": "task",
  "taskId": "build-7f3a9c2e",
  "status": "working",
  "statusMessage": "Compiling, 40 of 212 files done",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:03:07Z",
  "ttlMs": null,
  "pollIntervalMs": 10000
}
```

| 필드 | Claude Code의 처리 방식 |
| - | - |
| `resultType` | 응답을 작업으로 표시하려면 `"task"`로 설정합니다. 이 필드가 없으면 Claude Code는 응답을 일반 결과로 읽습니다 |
| `taskId` | 필수입니다. 공백 없는 출력 가능한 ASCII 문자 최대 128자여야 하며, 그렇지 않으면 Claude는 `MCP server "<name>" returned a malformed task handle for tool "<tool>"`로 시작하는 도구 오류를 받습니다. 재개 후 Claude Code가 새 연결에서 이 ID에 대해 문의하므로, 여러 연결에 걸쳐 이 ID에 응답할 수 있도록 유지해야 합니다 |
| `status` | 필수입니다. `working`, `input_required`, `completed`, `failed`, `cancelled` 중 하나입니다. 다른 값은 `Unsupported result type` 오류를 발생시킵니다 |
| `createdAt`, `lastUpdatedAt`, `ttlMs` | 작업 확장에서 필수이며, `ttlMs`는 `null`일 수 있습니다. Claude Code는 `ttlMs`가 지났다는 이유로 작업을 버리지 않습니다 |
| `pollIntervalMs` | 선택 사항입니다. `tasks/get` 요청 사이의 밀리초 간격이며, 각 `tasks/get` 응답에서 다시 읽습니다. 클라우드 외부에서는 Claude Code가 이 값을 250에서 30000 사이로 제한하고, 필드가 없거나 `null`이면 2000을 사용합니다. 클라우드의 경우 [유지 시간과 폴링 간격 선택하기](#choose-a-time-to-live-and-a-poll-interval)를 참조하세요 |
| `statusMessage` | 선택 사항입니다. `/tasks`는 이 첫 응답이 아니라 최신 `tasks/get` 응답의 값을 표시하며, 이 필드를 생략한 응답은 값을 지웁니다. [Claude Code의 상태 메시지](#status-messages-on-an-mcp-task)가 대신 표시될 수 있습니다 |

Claude Code는 `createdAt`, `lastUpdatedAt`, `ttlMs`를 생략하거나 `pollIntervalMs`를 `null`로 설정한 작업 응답도 허용합니다. v2.1.317 이전에는 이 경우 호출이 `Unsupported result type` 오류와 함께 실패했습니다. 이전 버전과도 호환되도록 하려면 작업 확장에서 필수인 세 필드를 보내고, `pollIntervalMs`는 숫자로 보내거나 아예 보내지 마세요.

HTTP 또는 claude.ai 커넥터 서버에서는 작업 응답이 [요청별 타이머](#time-limits-on-mcp-tool-calls) 내에 시작되어야 하므로, 먼저 작업을 수락하고 응답한 다음 실제 작업을 수행하세요.

#### 상태, 결과, 질문 보고하기

작업 응답 직후 Claude Code는 `{ "taskId": ... }`와 함께 `tasks/get`을 보내고, 이후 [폴링 간격](#choose-a-time-to-live-and-a-poll-interval)마다 한 번씩 반복합니다. 작업 확장에 따라 응답에는 `taskId`, `status`, `createdAt`, `lastUpdatedAt`, `ttlMs`와 함께 `"resultType": "complete"`가 포함되어야 합니다. `ttlMs`는 `null`일 수 있으며, `statusMessage`와 `pollIntervalMs`는 선택 사항입니다.

다음 예시는 빌드가 완료되었음을 보고합니다.

```json theme={null}
{
  "resultType": "complete",
  "taskId": "build-7f3a9c2e",
  "status": "completed",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:09:41Z",
  "ttlMs": null,
  "result": {
    "content": [{ "type": "text", "text": "Build succeeded: 212 files, 0 warnings" }]
  }
}
```

| 상태, 메서드 또는 응답 | Claude Code의 처리 방식 |
| - | - |
| `working` | 계속 폴링합니다 |
| `completed` | 최상위 `result` 객체의 일반 `tools/call` 결과를 Claude에 전달합니다. 그 안의 `isError: true`는 실패로 보고됩니다 |
| `failed` | 최상위 `error` 객체 `{ code, message, data }`의 `message`를 Claude에 전달합니다. 작업 확장은 실패한 작업에 이 객체를 요구합니다. 해당 `message`가 없으면 Claude는 대신 `statusMessage`를 받고, 그것도 없으면 `Task failed`를 받습니다 |
| `cancelled` | Claude에 `statusMessage`를 전달하고, 없으면 `Task was cancelled by the server`를 전달합니다 |
| `input_required` | 직접 선택한 키를 `{ method, params }`에 매핑하는 객체인 `inputRequests`를 읽습니다. Claude Code는 각 키에 `{ taskId, inputResponses }`와 함께 `tasks/update`를 통해 한 번씩 응답하며, 여기서 `inputResponses`는 같은 키를 해당 요청의 결과에 매핑합니다. 작업당 16개를 초과하는 키는 무시됩니다 |
| `inputRequests`의 메서드 | `elicitation/create`는 대화형 터미널 세션에서 사람에게 전달됩니다. 클라우드의 경우 [사람이 응답할 수 있는 위치](#mcp-task-questions-in-the-cloud)를 참조하세요. `roots/list`는 클라우드 외부에서 제공됩니다. [클라우드 세션과 claude.ai 채팅](#mcp-tasks-in-the-cloud)에서는 이에 의존하지 마세요. Claude Code가 요청을 처리할 수 없으면 서버에 작업 취소를 요청합니다 |
| 기타 `status` 값 | Claude Code는 서버에 작업 취소를 요청하고 Claude에 실패로 보고합니다 |
| JSON-RPC 오류 `-32602` | 알 수 없는 작업 ID로 읽습니다. 클라우드 외부의 백그라운드 작업의 경우 Claude Code는 최대 5분 동안 계속 문의한 다음, 결과를 알 수 없음으로 Claude에 보고합니다. 클라우드 세션과 claude.ai 채팅에서도 약 5분간의 재시도 후 [서버가 더 이상 작업을 알지 못한다는](#mcp-task-results-in-the-cloud) 보고가 있을 것으로 예상하세요 |
| `tasks/cancel` | 예를 들어 서버가 연결된 상태에서 Claude나 사람이 작업을 중지할 때 전송됩니다. 종료 시에는 전송되지 않습니다 |
| `tasks/result`, `tasks/list`, `notifications/tasks` | 사용되지 않으므로 결과는 `tasks/get` 응답에 포함하세요 |

#### 유지 시간과 폴링 간격 선택하기

완료된 작업의 결과는 최소 1시간, 가능하면 그보다 오래 보관하세요. 원격 서버의 작업이 실행되는 동안 사람이 종료했다가 나중에 [세션을 재개](#exit-clear-or-resume-while-an-mcp-task-runs)할 수 있습니다. 이때 서버가 여전히 작업을 알고 있어야만 Claude가 결과를 받을 수 있습니다.

`tools/call` 응답과 `tasks/get` 응답에서 `ttlMs`와 `pollIntervalMs`를 모두 밀리초 단위로 설정합니다.

* **`ttlMs`**: 작업 생성 시점부터 계산하여 서버가 작업을 보관하는 기간을 보고합니다. 가장 긴 실행 시간에 결과 보관 시간을 더한 값을 보내세요. 예를 들어 30분 작업과 1시간 보관이라면 `5400000`입니다. 서버가 시간 제한 없이 작업을 보관한다면 `null`을 보내세요
* **`pollIntervalMs`**: 1분 이상 실행되는 작업에는 10000에서 30000을 보내 서버가 응답해야 하는 상태 확인 횟수를 줄이세요. 더 짧은 작업에는 2000을 보내 Claude가 결과를 더 빨리 받도록 하세요

[클라우드 세션과 claude.ai 채팅](#mcp-tasks-in-the-cloud)에서는 상태 확인이 `pollIntervalMs`에서 요청한 것보다 덜 자주 발생할 수 있으므로 다음 간격을 고려하여 계획하세요.

* **새 작업**: 확인이 1000에서 30000 사이의 `pollIntervalMs`를 따를 것으로 예상하세요. 더 낮은 값은 1000으로 올라갈 수 있습니다. 필드를 생략하면 확인 간격은 최대 10초일 것으로 예상하세요
* **오래된 작업**: 작업이 1분을 넘으면 확인이 10초마다로, 10분이 지나면 30초마다로 느려질 수 있음을 고려하세요
* **30000을 초과하는 값**: 확인이 보낸 값 그대로 따라 결과가 지연될 수 있으므로 30000 이하로 유지하세요

### 플러그인 제공 MCP 서버

[플러그인](https://code.claude.com/docs/ko/plugins/overview.md)은 플러그인을 활성화할 때 도구와 통합을 제공하는 MCP 서버를 번들로 포함할 수 있습니다.

**플러그인 MCP 서버의 작동 방식**:

* 플러그인은 플러그인 루트의 `.mcp.json` 또는 `plugin.json` 내에 인라인으로 MCP 서버를 정의합니다
* 플러그인을 활성화하면 Claude Code가 해당 MCP 서버를 자동으로 시작합니다
* Claude Code는 수동으로 구성된 MCP 도구와 함께 플러그인 MCP 도구를 제공합니다
* 플러그인 서버는 `/mcp` 명령이 아니라 플러그인을 설치하거나 제거하여 추가하고 제거합니다. 그래도 `/mcp`에서 [설치된 플러그인 서버를 끌](#disable-a-server-without-removing-it) 수 있으며, 이렇게 하면 플러그인을 제거하지 않고도 Claude Code가 해당 서버에 연결하지 않습니다

**플러그인 MCP 구성 예시**:

플러그인 루트의 `.mcp.json`:

```json theme={null}
{
  "mcpServers": {
    "database-tools": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/db-server",
      "args": ["--config", "${CLAUDE_PLUGIN_ROOT}/config.json"],
      "env": {
        "DB_URL": "${DB_URL}"
      }
    }
  }
}
```

또는 `plugin.json` 내 인라인:

```json theme={null}
{
  "name": "my-plugin",
  "mcpServers": {
    "plugin-api": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/api-server",
      "args": ["--port", "8080"]
    }
  }
}
```

**플러그인 MCP 기능**:

* **자동 수명 주기**: 서버는 다음 시점에 연결 및 연결 해제됩니다.
  * 세션 시작 시 Claude Code는 활성화된 플러그인의 서버를 자동으로 연결합니다. `/mcp`에서 이전에 사용한 원격(HTTP 또는 SSE) 플러그인 서버는 대신 [`cached` 상태](#server-status-detail)로 표시될 수 있으며, Claude가 해당 서버의 도구를 처음 호출할 때 Claude Code가 연결합니다. stdio 플러그인 서버의 연결이 15분 이내에 실패한 경우 Claude Code는 [연결을 건너뜁니다](https://code.claude.com/docs/ko/errors.md#skipping-connection-recent-failure-cached)
  * 세션 중에 플러그인을 활성화하거나 비활성화하면 변경 사항이 적용될 때 Claude Code가 해당 MCP 서버를 연결하거나 연결 해제합니다. 적용 시점은 [재시작 없이 플러그인 변경 사항 적용하기](https://code.claude.com/docs/ko/plugins/cli-reference.md#reload-plugins)에서 설명합니다. 대화형 터미널이 없는 세션에서는 `/reload-plugins`가 플러그인 MCP 서버를 연결하거나 연결 해제하지 않으며, 해당 변경 사항은 다음 세션에서 적용됩니다
  * 다시 로드할 때 Claude Code는 구성이 변경되지 않은 플러그인 서버의 활성 연결을 유지하며, Agent SDK에서 해당 서버를 지정하지 않고 [세션의 MCP 서버 목록을 교체](https://code.claude.com/docs/ko/agent-sdk/typescript.md#mcpsetserversresult)할 때도 마찬가지입니다
  * v2.1.246 이상에서 [`/cd`로 세션을 이동](https://code.claude.com/docs/ko/permissions#move-the-session-to-another-directory)하면 Claude Code는 새 디렉터리의 설정이 활성화하는 플러그인의 서버를 연결하고 더 이상 활성화되지 않은 플러그인의 서버를 연결 해제하므로, 이동 후 `/reload-plugins`를 실행할 필요가 없습니다
  * [클라우드 세션](https://code.claude.com/docs/ko/claude-code-on-the-web.md)에서는 유휴 세션이 깨어난 직후처럼 아직 연결되지 않은 플러그인 서버에 대한 MCP 호출이 필요에 따라 서버를 시작하고 연결될 때까지 기다립니다
* **경로 플레이스홀더**: `${CLAUDE_PLUGIN_ROOT}`는 플러그인의 설치 디렉터리로, `${CLAUDE_PLUGIN_DATA}`는 플러그인의 [영구 상태](https://code.claude.com/docs/ko/plugins/components.md#path-variables-and-persistent-data) 디렉터리로, `${CLAUDE_PROJECT_DIR}`는 안정적인 프로젝트 루트로 해석됩니다. 치환은 다음에 적용됩니다.
  * `stdio` 서버: `command`, `args`, `env`
  * `http`, `sse`, `ws` 서버: `url`, `headers`, `headersHelper`
* **사용자 환경 접근**: 수동으로 구성된 서버와 동일한 환경 변수에 접근할 수 있습니다
* **다양한 전송 유형**: stdio, SSE, HTTP, WebSocket 전송을 지원하지만, 전송 지원은 서버마다 다를 수 있습니다

플러그인 서버는 `/mcp`에서 플러그인에서 제공된 것임을 나타내는 표시와 함께 나타납니다.

`claude mcp get`은 플러그인의 stdio 또는 WebSocket 서버에 구성된 값에 자격 증명이 포함될 수 있으므로 이를 숨깁니다.

* **stdio 서버**: `Command: stdio`, 빈 `Args:` 줄, 그리고 각 환경 변수를 `NAME=[REDACTED]`로 출력합니다
* **WebSocket 서버**: `URL: ws`와 각 헤더를 `<name>: [REDACTED]`로 출력하며, `claude mcp list`는 URL 대신 `ws`를 표시합니다

플러그인이 구성한 내용을 보려면 [디스크에서 플러그인을 찾아](https://code.claude.com/docs/ko/plugins/loading.md#find-plugins-on-disk) 해당 `.mcp.json` 또는 `plugin.json`을 읽으세요.

**플러그인 MCP 도구 이름**:

플러그인에 번들된 MCP 서버의 도구는 호출 가능한 이름에 플러그인 이름과 서버 키를 모두 포함합니다. 전체 형식은 `mcp__plugin_<plugin-name>_<server-name>__<tool-name>`이며, `A-Z`, `a-z`, `0-9`, `_`, `-` 이외의 문자는 `_`로 대체됩니다. `my-plugin`이라는 플러그인에 번들된 `database-tools` 서버의 경우, `query` 도구는 다음과 같이 호출할 수 있습니다.

```
mcp__plugin_my-plugin_database-tools__query
```

[권한 규칙](https://code.claude.com/docs/ko/permissions.md), 스킬의 `allowed-tools` 목록, [서브에이전트의 `tools` 필드](https://code.claude.com/docs/ko/sub-agents#available-tools) 또는 [훅 matcher](https://code.claude.com/docs/ko/hooks.md#match-mcp-tools)에서 도구를 참조할 때는 이 전체 이름을 사용하세요. `mcp__database-tools__.*`처럼 서버 키만으로 작성된 훅 matcher는 플러그인에 번들된 서버에 대해 절대 실행되지 않습니다.

서버 자체는 `plugin:my-plugin:database-tools`처럼 범위가 지정된 이름 `plugin:<plugin-name>:<server-name>`으로 등록됩니다. [`mcp_tool` 훅의 `server` 필드](https://code.claude.com/docs/ko/hooks#mcp-tool-hook-fields)처럼 구성된 서버 이름이 필요한 곳에서는 이 이름을 사용하세요.

플러그인에 MCP 서버를 번들로 포함하는 방법에 대한 자세한 내용은 [플러그인 구성 요소 참조](https://code.claude.com/docs/ko/plugins/components.md#mcp-servers)를 참조하세요.

## MCP 설치 범위

MCP 서버는 세 가지 범위에서 구성할 수 있습니다. 선택한 범위에 따라 서버가 로드되는 프로젝트와 구성을 팀과 공유할지 여부가 결정됩니다. 관리자는 [관리형 구성](#managed-mcp-configuration)을 통해 모든 사용자에게 서버를 배포하거나 제공할 수도 있습니다.

| 범위 | 로드 위치 | 팀과 공유 | 저장 위치 |
| - | - | - | - |
| [로컬](#local-scope) | 현재 프로젝트만 | 아니요 | `~/.claude.json` |
| [프로젝트](#project-scope) | 현재 프로젝트만 | 예, 버전 관리를 통해 | 프로젝트 루트의 `.mcp.json` |
| [사용자](#user-scope) | 모든 프로젝트 | 아니요 | `~/.claude.json` |

### 로컬 범위

로컬 범위가 기본값입니다. 로컬 범위 서버는 해당 서버를 추가한 프로젝트에서만 로드되며 사용자 본인만 사용할 수 있습니다. Claude Code는 이 서버를 `~/.claude.json`의 해당 프로젝트 경로 아래에 저장합니다. 개인 개발 서버, 실험적 구성 또는 버전 관리에 포함하고 싶지 않은 자격 증명이 있는 서버에는 로컬 범위를 사용합니다.

> [!NOTE]
>
> MCP 서버의 "로컬 범위"라는 용어는 일반적인 로컬 설정과 다릅니다. MCP 로컬 범위 서버는 `~/.claude.json`(홈 디렉터리)에 저장되는 반면, 일반 로컬 설정은 `.claude/settings.local.json`(프로젝트 디렉터리)을 사용합니다. 설정 파일 위치에 대한 자세한 내용은 [설정](https://code.claude.com/docs/ko/settings.md#where-settings-live)을 참조하세요.

```bash theme={null}
# Add a local-scoped server (default)
claude mcp add --transport http stripe https://mcp.stripe.com

# Explicitly specify local scope
claude mcp add --transport http stripe --scope local https://mcp.stripe.com
```

이 명령은 `~/.claude.json` 안의 현재 프로젝트 항목에 서버를 기록합니다. 아래 예시는 `/path/to/your/project`에서 명령을 실행했을 때의 결과를 보여 줍니다.

```json theme={null}
{
  "projects": {
    "/path/to/your/project": {
      "mcpServers": {
        "stripe": {
          "type": "http",
          "url": "https://mcp.stripe.com"
        }
      }
    }
  }
}
```

### 프로젝트 범위

프로젝트 범위 서버는 프로젝트 루트 디렉터리의 `.mcp.json` 파일에 구성을 저장하여 팀 협업을 가능하게 합니다. 프로젝트 범위 서버를 추가하면 Claude Code가 적절한 구성 구조로 이 파일을 자동으로 생성하거나 업데이트합니다. 팀의 모든 구성원이 동일한 MCP 도구와 서비스를 사용할 수 있도록 `.mcp.json`을 버전 관리에 체크인합니다.

```bash theme={null}
# Add a project-scoped server
claude mcp add --transport http shared-server --scope project https://example.com/mcp
```

생성되는 `.mcp.json` 파일은 표준화된 형식을 따릅니다.

```json theme={null}
{
  "mcpServers": {
    "shared-server": {
      "type": "http",
      "url": "https://example.com/mcp"
    }
  }
}
```

보안상의 이유로 Claude Code는 대화형 세션에서 `.mcp.json` 파일의 프로젝트 범위 서버를 사용하기 전에 승인을 요청합니다. 이러한 승인 선택을 초기화하려면 `claude mcp reset-project-choices`를 실행합니다.

`claude -p` 실행, [Agent SDK](https://code.claude.com/docs/ko/headless.md) 세션, [프로젝트](https://code.claude.com/docs/ko/claude-projects.md#what-threads-pick-up-from-your-repositories) 스레드 외부의 [클라우드 세션](https://code.claude.com/docs/ko/claude-code-on-the-web.md)에서는 Claude Code가 해당 프롬프트를 표시할 수 없으므로 묻지 않고 프로젝트 범위 서버를 로드합니다. 또한 사용자 설정이나 관리형 설정에 [`skipDangerousModePermissionPrompt`](https://code.claude.com/docs/ko/settings-reference#skipdangerousmodepermissionprompt)가 설정된 상태에서 `bypassPermissions` 모드로 시작한 세션에서도 Claude Code는 프롬프트를 건너뜁니다. 그래도 서버를 제외하려면 다음을 수행합니다.

* 서버를 [`disabledMcpjsonServers`](https://code.claude.com/docs/ko/settings-reference#disabledmcpjsonservers)에 추가합니다. 이렇게 하면 모든 권한 모드에서 해당 서버가 차단됩니다.
* [`--setting-sources`](https://code.claude.com/docs/ko/cli-reference#cli-flags) 또는 SDK의 `settingSources` 옵션으로 프로젝트 설정을 완전히 제외합니다.
* [`--strict-mcp-config`](https://code.claude.com/docs/ko/cli-reference#cli-flags)로 세션을 시작합니다. 그러면 Claude Code는 `--mcp-config`로 전달한 서버를 로드하고 `.mcp.json` 등의 위치에 구성된 서버는 건너뜁니다. Claude Code가 로드하지 않는 프로젝트 범위 서버에 대해 승인 프롬프트를 건너뛰려면 Claude Code v2.1.246 이상이 필요합니다. 관리형 MCP 파일이 있을 때 이 플래그가 어떻게 동작하는지는 [managed-mcp.json을 통한 독점 제어](https://code.claude.com/docs/ko/managed-mcp.md#exclusive-control-with-managed-mcp-json)를 참조하세요.

저장소에 커밋된 승인이 워크스페이스 신뢰와 어떻게 상호 작용하는지는 [프로젝트 서버 승인과 워크스페이스 신뢰](#project-server-approvals-and-workspace-trust)에서 다룹니다.

### 사용자 범위

사용자 범위 서버는 `~/.claude.json`에 저장되며 프로젝트 간 접근성을 제공하므로, 사용자 계정에만 비공개로 유지되면서도 머신의 모든 프로젝트에서 사용할 수 있습니다. 이 범위는 개인 유틸리티 서버, 개발 도구 또는 여러 프로젝트에서 자주 사용하는 서비스에 적합합니다.

```bash theme={null}
# Add a user server
claude mcp add --transport http hubspot --scope user https://mcp.hubspot.com/anthropic
```

### 범위 계층 구조와 우선순위

동일한 서버가 여러 곳에 정의되어 있으면 Claude Code는 우선순위가 가장 높은 소스의 정의를 사용하여 해당 서버에 한 번만 연결합니다. 해당 소스의 서버 항목 전체가 사용되며, 필드는 범위 간에 병합되지 않습니다.

1. 로컬 범위
2. 프로젝트 범위
3. 사용자 범위
4. [플러그인 제공 서버](https://code.claude.com/docs/ko/plugins/components.md#mcp-servers)
5. [claude.ai 커넥터](#use-mcp-servers-from-claude-ai). `claude -p`, Agent SDK, VS Code 세션에서는 커넥터가 플러그인 제공 서버보다 우선순위가 높습니다.

Claude Code는 세 가지 범위 간의 중복을 이름으로 판별합니다. 플러그인과 커넥터는 엔드포인트로 판별하므로, 위의 활성화된 서버와 동일한 URL 또는 명령을 가리키는 항목은 중복으로 간주됩니다.

두 URL 표기가 스킴 또는 호스트의 대소문자, `https`의 `:443`과 같은 스킴의 기본 포트, 또는 후행 슬래시만 다른 경우 동일한 엔드포인트로 간주됩니다. 경로, 쿼리 문자열, userinfo 또는 기본값이 아닌 포트가 다르면 별개의 서버가 됩니다.

조직이 [`managedMcpServers`](https://code.claude.com/docs/ko/managed-mcp#provide-servers-through-managed-settings) 관리형 설정을 통해 제공하는 서버는 이들 모두보다 우선순위가 높으므로, 이 중 하나가 해당 서버와 중복되면 Claude Code는 조직의 정의로 연결합니다. Claude Code v2.1.259 이상이 필요합니다.

### `.mcp.json`의 환경 변수 확장

Claude Code는 `.mcp.json` 파일에서 환경 변수 확장을 지원하므로, 팀은 구성을 공유하면서도 머신별 경로와 API 키 같은 민감한 값에 대해 유연성을 유지할 수 있습니다.

서버의 `command`, `args`, `env`, `url` 또는 `headers` 값에서 다음 두 가지 형식 중 하나로 환경 변수를 참조할 수 있습니다.

* `${VAR}`: 환경 변수 `VAR`의 값으로 확장됩니다
* `${VAR:-default}`: `VAR`이 설정되어 있으면 `VAR`의 값으로 확장되고, 설정되어 있지 않으면 `default`로 확장됩니다

#### 변수 확장 예시

이 서버 항목에서 URL은 `API_BASE_URL`의 값 뒤에 `/mcp`가 붙은 형태이고 기본값은 `https://api.example.com`이며, API 키는 `API_KEY`에서 가져옵니다.

```json theme={null}
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

#### 기본값이 없는 설정되지 않은 변수

참조된 환경 변수가 설정되어 있지 않고 기본값도 없는 경우에도 구성은 로드됩니다. Claude Code는 `claude mcp list` 출력에서 해당 서버에 대한 변수 누락 경고를 보고하고, 확장되지 않은 `${VAR}` 텍스트를 그대로 사용합니다. 서버가 의도한 값으로 시작되도록 변수를 설정하거나 `:-default` 폴백을 추가합니다. 원격 서버의 `url`과 `headers`에서는 일부 자격 증명 변수가 경고 없이 [빈 값으로 읽힙니다](#credential-variables-that-read-as-empty).

#### 빈 문자열로 설정된 변수

변수를 빈 문자열로 설정하면 설정된 것으로 간주되므로, `${VAR:-default}` 참조는 `default`가 아니라 빈 문자열로 확장됩니다. [예시 서버](#example-with-variable-expansion)에서 `API_BASE_URL`을 빈 문자열로 설정하면 `url`은 `/mcp`가 되고 `claude mcp list`는 `'url' is not a valid URL`을 보고합니다. 기본값을 사용하려면 변수를 빈 문자열로 설정하지 말고 설정을 해제합니다.

#### 빈 값으로 읽히는 자격 증명 변수

원격 서버의 `url`과 `headers`에서 Claude Code는 환경의 자격 증명 변수를 확장하지 않고 빈 값으로 읽습니다. 이렇게 하면 프로젝트의 `.mcp.json`이나 플러그인이 사용자의 Claude Code 또는 클라우드 제공업체 자격 증명을 그 안에 명시된 서버로 보내는 것을 방지할 수 있습니다. `Bearer ${ANTHROPIC_AUTH_TOKEN}`이라고 작성하면 서버는 자격 증명 없이 `Bearer `만 받게 되어 요청을 거부하며, 일반적으로 `401`을 반환합니다. Claude Code는 이를 연결 실패로 보고합니다.

해당되는 이름은 다음과 같습니다.

* `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` 등 Claude Code 자체의 자격 증명
* `AWS_BEARER_TOKEN_BEDROCK` 등 클라우드 제공업체의 자격 증명
* `HTTPS_PROXY`, `NPM_TOKEN` 등 환경에 포함된 기타 자격 증명

해당되는 이름은 변수 설정 여부와 관계없이 빈 값으로 읽히며, 여기에 지정한 `:-default` 폴백은 무시됩니다. `ANTHROPIC_BASE_URL`과 같은 제공업체 기본 URL은 계속 확장되므로 `"url": "${ANTHROPIC_BASE_URL}/mcp"`는 작동합니다. 단, URL 값 자체에 사용자 이름과 비밀번호 같은 자격 증명이 포함되어 있는 경우는 예외입니다.

`API_KEY`와 같이 이 집합에 속하지 않는 이름은 작성한 대로 확장됩니다. 해당되는 자격 증명 중 하나를 서버에 제공하려면 직접 정한 이름의 변수에 복사한 다음 그 이름을 참조합니다.

원격 서버의 `url` 또는 `headers`가 사용자가 설정한 해당 변수를 참조하면, Claude Code는 디버그 로그 줄에 그 이름을 기록합니다. 해당 줄을 확인하려면 `claude --debug-file /tmp/claude-debug.log`를 실행하고 해당 파일에서 `never expanded toward a remote server`를 검색합니다.

#### `/mcp` 및 CLI 출력에서 참조가 표시되는 방식

로컬, 프로젝트 또는 사용자 [범위](#mcp-installation-scopes)의 서버에 대해 다음 사용 환경에서는 `${VAR}` 참조가 확인된 값이 아니라 이름으로 표시됩니다.

* 서버의 `/mcp` 세부 정보 보기에 있는 URL 또는 명령줄
* `claude mcp list` 및 `claude mcp get` 출력

`/mcp` 세부 정보 보기는 Claude Code v2.1.268 이상에서 참조를 이 방식으로 표시합니다.

조직이 `managedMcpServers` 설정을 통해 제공하는 서버의 경우, 이러한 사용 환경에는 [URL의 호스트만](https://code.claude.com/docs/ko/managed-mcp.md#what-users-can-see-and-change) 표시됩니다.

연결이 실패할 때 `claude mcp list`, `claude mcp get`, `/mcp`에 표시되는 내용을 확인하려면 [서버 상태 세부 정보](#server-status-detail)를 참조하세요.

## 실제 예

### 예: 코드 검토를 위해 GitHub에 연결

GitHub의 원격 MCP 서버는 헤더로 전달된 GitHub 개인 액세스 토큰으로 인증합니다. 하나를 얻으려면 [GitHub 토큰 설정](https://github.com/settings/personal-access-tokens)을 열고, Claude가 작업하려는 리포지토리에 액세스할 수 있는 새로운 세분화된 토큰을 생성한 다음 서버를 추가하세요:

```bash theme={null}
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

`YOUR_GITHUB_PAT`를 개인 액세스 토큰으로 바꾸세요. `claude mcp add` 명령은 자격 증명을 검증하지 않고 구성을 저장하므로 여기서 자리 표시자 값이 허용되지만 서버는 나중에 연결하지 못합니다. 연결을 확인하려면 `/mcp`를 실행하고 서버의 행에 체크 표시가 나타나는지 확인하세요. 잘못된 자격 증명이 있는 서버는 대신 ✘를 표시하며, 해당 [실패 세부 정보](#server-status-detail)에는 서버가 반환한 HTTP 상태(예: 401)가 포함됩니다.

그런 다음 GitHub로 작업합니다:

```text wrap theme={null}
PR #456을 검토하고 개선 사항을 제안하세요
```

```text wrap theme={null}
방금 발견한 버그에 대한 새 이슈를 생성하세요
```

```text wrap theme={null}
나에게 할당된 모든 열린 PR을 보여주세요
```

### 예: PostgreSQL 데이터베이스 쿼리

[DBHub](https://github.com/bytebase/dbhub), `@bytebase/dbhub` 패키지는 `--dsn`에서 전달하는 연결 문자열을 통해 Claude를 관계형 데이터베이스에 연결하는 MCP 서버입니다. Claude가 실행하는 쿼리가 데이터를 수정할 수 없도록 연결 문자열에서 읽기 전용 데이터베이스 사용자를 사용하세요:

```bash theme={null}
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:pass@prod.db.com:5432/analytics"
```

서버가 시작되는지 확인하려면 `/mcp`를 실행하고 `db` 행에 체크 표시가 나타나는지 확인하세요.

그런 다음 자연스럽게 데이터베이스를 쿼리합니다:

```text wrap theme={null}
이번 달 총 수익은 얼마입니까?
```

```text wrap theme={null}
주문 테이블의 스키마를 보여주세요
```

```text wrap theme={null}
지난 90일 동안 구매하지 않은 고객을 찾으세요
```

## 원격 MCP 서버로 인증

많은 클라우드 기반 MCP 서버는 인증이 필요합니다. Claude Code는 보안 연결을 위해 OAuth 2.0을 지원합니다.

Claude Code는 서버가 `401 Unauthorized` 또는 `403 Forbidden`으로 응답할 때 원격 서버가 인증이 필요한 것으로 표시합니다. Claude Code가 표시하는 내용은 서버에 따라 다릅니다.

* 아직 로그인하지 않은 서버의 경우, 두 상태 코드 중 하나가 `/mcp`에서 플래그되어 OAuth 흐름을 완료할 수 있습니다.
* [claude.ai 커넥터](#use-mcp-servers-from-claude-ai)의 경우, claude.ai가 세션 토큰을 거부하여 발생한 `401`은 커넥터를 플래그하지 않습니다. 커넥터를 다시 인증해도 로그인을 수정할 수 없기 때문입니다. Claude Code는 대신 [세션 토큰 거부 상태](https://code.claude.com/docs/ko/errors.md#claude-ai-rejected-the-session-token)를 표시합니다.
* `headers`에서 구성했거나 [`headersHelper`](#use-dynamic-headers-for-custom-authentication)를 통해 구성한 `Authorization` 헤더가 있는 서버의 경우, 연결 중 `401` 또는 `403`은 서버를 플래그하지 않습니다. 수정할 자격 증명은 구성한 것이기 때문입니다. Claude Code는 대신 연결이 실패했다고 보고합니다. 해당 헤더를 `${VAR}` 참조에서 설정한 경우, 해당 변수가 Claude Code가 [빈 값으로 읽는](#credential-variables-that-read-as-empty) 변수 중 하나인지 확인하세요.
* [클라우드 세션에 전달된](#how-connectors-reach-claude-code) 커넥터의 경우, Claude Code는 세션의 프록시가 claude.ai에서 부여한 인가로 커넥터에 인증하기 때문에 로그인 흐름을 실행하지 않습니다. 거기서 커넥터를 다시 인가해야 할 때는 세션이 아닌 [claude.ai/customize/connectors](https://claude.ai/customize/connectors)에서 다시 연결하세요.

이미 로그인한 OAuth 서버가 `401 Unauthorized`로 저장된 토큰을 거부하면, Claude Code는 새 토큰을 사용하거나 사용하지 않고 다시 연결합니다.

* **저장된 로그인에 새로 고침 토큰이 있는 경우**: 토큰을 새로 고치고, 다시 연결하고, 요청을 한 번 재시도합니다. 해당 재시도도 실패한 경우에만 `/mcp`에서 서버를 플래그합니다.
* **저장된 로그인에 새로 고침 토큰이 없는 경우**: 토큰 없이 한 번 연결합니다. 서버가 응답하면 로그아웃된 상태에서도 해당 서버의 도구가 작동하며, 거부된 토큰은 삭제됩니다. 서버가 해당 연결도 거부하면 `/mcp`에 서버에 인증이 필요하다고 표시됩니다.

macOS의 `claude -p` 또는 Agent SDK 실행에서는 Claude Code가 저장된 토큰을 읽을 수 없는 동안 보낸 요청이 [저장된 자격 증명 오류](https://code.claude.com/docs/ko/errors.md#couldnt-read-the-stored-credentials-for-mcp-server)로 실패합니다.

서버가 저장된 새로 고침 토큰을 거부하면, Claude Code는 즉시 `/mcp`를 가리키는 알림을 표시합니다. `/mcp`를 열고 서버에서 **Re-authenticate**를 선택하여 다음 도구 호출이 실패하기 전에 다시 로그인하세요.

자체 인가 서버를 가리키는 `WWW-Authenticate` 헤더를 반환하는 사용자 정의 서버는 다른 원격 서버와 동일한 자동 검색을 받습니다.

Claude Code는 또한 하나 이상의 구성된 서버가 인증이 필요할 때 시작 알림을 표시하므로 `/mcp`를 열어서 어떤 서버가 로그인이 필요한지 확인할 필요가 없습니다. 이 알림은 Claude Code에서 로그인할 수 있는 서버만 계산합니다. v2.1.218 이전에는 claude.ai에서 연결되지 않은 [claude.ai 커넥터](#use-mcp-servers-from-claude-ai)도 계산했으며, 이는 claude.ai 설정에서만 연결할 수 있습니다.

알림은 각 서버를 한 번 발표하고 해당 서버가 연결되어 다시 로그인이 필요할 때까지 이후 시작 시 계산에서 제외합니다. `/mcp`는 여전히 로그인이 필요한 모든 서버를 나열합니다.

`claude -p` 또는 Agent SDK 실행에는 `/mcp` 패널이 없으므로 Claude Code는 그곳에서 OAuth 흐름을 실행할 수 없습니다. 인증이 필요한 서버를 사용하려면 먼저 대화형 세션에서 로그인을 완료하세요. 세션에서 `/mcp`를 실행하거나 셸에서 `claude mcp login <name>`을 실행하면 됩니다. [도구 검색](#scale-with-mcp-tool-search)이 활성화된 `claude -p` 또는 Agent SDK 실행 중에 구성된 서버가 인증이 필요하면, Claude Code는 서버를 인가할 때까지 해당 서버의 도구를 사용할 수 없음을 Claude에 알립니다.

서버에 대해 `headers.Authorization`을 구성했고 서버가 해당 헤더를 거부하면, Claude Code는 OAuth로 폴백하는 대신 연결이 실패했다고 보고합니다. 토큰이 MCP 엔드포인트에 유효한지 확인하거나 헤더를 제거하여 OAuth 흐름을 사용하세요.

**1. 인증이 필요한 서버 추가**

[MCP 빠른 시작](https://code.claude.com/docs/ko/mcp-quickstart.md#connect-a-server-that-requires-sign-in)에서 이미 `sentry` 서버를 추가한 경우 이 단계를 건너뛰세요. 같은 서버 이름으로 같은 범위에서 `claude mcp add`를 다시 실행하면 `MCP server sentry already exists in local config`로 실패합니다. 그렇지 않으면 다음을 실행하세요.

```bash theme={null}
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

**2. Claude Code 내에서 /mcp 명령 사용**

Claude Code에서 다음 명령을 사용하세요.

```text wrap theme={null}
/mcp
```

그런 다음 브라우저의 단계를 따라 로그인하세요.

> [!TIP]
>
> 팁:
>
> * 인증 토큰은 안전하게 저장되고 자동으로 새로 고쳐집니다.
> * `/mcp` 메뉴에서 "Clear authentication"을 사용하여 액세스를 취소합니다.
> * 브라우저가 자동으로 열리지 않으면 제공된 URL을 복사하여 수동으로 엽니다.
> * 인증 후 브라우저 리디렉션이 연결 오류로 실패하면 브라우저의 주소 표시줄에서 전체 콜백 URL을 복사하여 Claude Code에 나타나는 URL 프롬프트에 붙여넣으세요.
> * OAuth 인증은 HTTP 서버에서 작동합니다.

### 명령줄에서 인증

`claude mcp login <name>` 명령은 구성된 서버의 OAuth 흐름을 셸에서 직접 실행하므로 세션 내에서 `/mcp` 패널을 열 필요가 없습니다. claude.ai 커넥터의 경우 [셸에서 커넥터 다시 인가](https://code.claude.com/docs/ko/remote-control.md#authorize-a-connector-again-from-your-shell)를 따르세요.

```bash theme={null}
claude mcp login sentry
```

나중에 저장된 자격 증명을 지우려면 `claude mcp logout <name>`을 실행하세요.

`claude mcp login`은 SSH 세션 중이거나 디스플레이 서버가 없는 Linux에서와 같이 로컬 브라우저를 사용할 수 없을 때를 감지하고 브라우저를 열려고 시도하는 대신 인가 URL을 출력합니다. 로컬 머신에서 URL을 열고 브라우저의 주소 표시줄에서 전체 리디렉션 URL을 프롬프트에 다시 붙여넣으세요. 이 명령은 붙여넣기 단계를 위해 대화형 터미널이 필요하므로 `ssh -t`로 연결하세요. 로컬 브라우저가 감지되었을 때도 URL 프롬프트를 강제하려면 `--no-browser`를 전달하세요.

```bash theme={null}
claude mcp login sentry --no-browser
```

### 고정 OAuth 콜백 포트 사용

일부 MCP 서버는 미리 등록된 특정 리디렉션 URI가 필요합니다. 기본적으로 Claude Code는 OAuth 콜백을 위해 임의의 사용 가능한 포트를 선택합니다. `--callback-port`를 사용하여 포트를 고정하여 `http://localhost:PORT/callback` 형식의 사전 등록된 리디렉션 URI와 일치하도록 합니다. Claude Code v2.1.229에서 로그인이 리디렉션 URI 불일치로 실패하면 [사전 구성된 OAuth 자격 증명 사용](#use-pre-configured-oauth-credentials)의 버전 참고를 참조하세요.

`--callback-port`를 단독으로(동적 클라이언트 등록 사용) 또는 `--client-id`와 함께(사전 구성된 자격 증명 사용) 사용할 수 있습니다.

```bash theme={null}
# Fixed callback port with dynamic client registration
claude mcp add --transport http \
  --callback-port 8080 \
  my-server https://mcp.example.com/mcp
```

### 사전 구성된 OAuth 자격 증명 사용

일부 MCP 서버는 동적 클라이언트 등록을 통한 자동 OAuth 설정을 지원하지 않습니다. "Incompatible auth server: does not support dynamic client registration"과 같은 오류가 표시되면 서버에 사전 구성된 자격 증명이 필요합니다. Claude Code는 또한 동적 클라이언트 등록 대신 클라이언트 ID 메타데이터 문서(CIMD)를 사용하는 서버를 지원하며 이를 자동으로 검색합니다. 자동 검색이 실패하면 먼저 서버의 개발자 포털을 통해 OAuth 앱을 등록한 다음 서버를 추가할 때 자격 증명을 제공하세요.

**1. 서버로 OAuth 앱 등록**

서버의 개발자 포털을 통해 앱을 만들고 클라이언트 ID와 클라이언트 시크릿을 기록하세요.

등록 양식에서 리디렉션 URI를 요청하면 사용 가능한 포트를 선택하고 해당 포트로 `http://localhost:PORT/callback`을 입력하세요. 다음 단계에서 같은 포트를 사용합니다.

v2.1.229에서 Claude Code는 `http://127.0.0.1:PORT/callback`을 대신 보냈으며, 등록된 리디렉션 URI와 정확히 일치하는지 확인하는 서버는 리디렉션 URI 불일치로 로그인을 거부했습니다. Claude Code v2.1.231은 `localhost` 형식을 복원했습니다. v2.1.229에서 복구하려면 Claude Code를 업그레이드하거나 임시로 `http://127.0.0.1:PORT/callback` 형식을 서버의 등록된 리디렉션 URI에 추가하세요.

**2. 자격 증명으로 서버 추가**

탭은 두 명령을 모두 다룹니다. `claude mcp add`는 클라이언트 ID와 콜백 포트를 플래그로 사용하고, `claude mcp add-json`은 `oauth` 객체에서 사용합니다. 리디렉션 URI를 등록한 경우 콜백 포트를 해당 URI의 포트로 설정하세요.

> [tab] claude mcp add
>
> `--client-id`를 사용하여 앱의 클라이언트 ID를 전달하세요. `--client-secret` 플래그는 마스킹된 입력으로 시크릿을 묻습니다.
>
> ```bash theme={null}
> claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

> [tab] claude mcp add-json
>
> JSON 구성에 `oauth` 객체를 포함하고 `--client-secret`을 별도 플래그로 전달하세요.
>
> ```bash theme={null}
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' \
>   --client-secret
> ```

> [tab] claude mcp add-json (콜백 포트만)
>
> 콜백 포트만 고정하고 Claude Code가 클라이언트를 자동으로 등록하도록 하려면 `callbackPort`를 단독으로 설정하세요.
>
> ```bash theme={null}
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"callbackPort":8080}}'
> ```

> [tab] CI / env var
>
> 환경 변수를 통해 시크릿을 설정하여 대화형 프롬프트를 건너뛰세요.
>
> ```bash theme={null}
> MCP_CLIENT_SECRET=your-secret claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

**3. Claude Code에서 인증**

Claude Code에서 `/mcp`를 실행하고 브라우저 로그인 흐름을 따르세요.

> [!TIP]
>
> 팁:
>
> * 클라이언트 시크릿은 구성에 저장되지 않고 시스템 키체인(macOS) 또는 자격 증명 파일에 안전하게 저장됩니다.
> * 서버를 추가할 때만 클라이언트 시크릿을 설정할 수 있습니다. `claude mcp login` 또는 `/mcp`에서 인증할 때 Claude Code는 저장된 시크릿을 사용하며 시크릿을 묻거나 `MCP_CLIENT_SECRET`을 읽지 않습니다.
> * 나중에 시크릿을 추가하거나 변경하려면 `claude mcp remove <name>`으로 서버를 제거한 다음 `--client-secret`을 지정하고 이전과 같은 `--scope`로 다시 추가하세요.
> * 서버가 시크릿이 없는 공개 OAuth 클라이언트를 사용하면 `--client-secret` 없이 `--client-id`만 사용하세요.
> * 이 플래그는 HTTP 및 SSE 전송에만 적용됩니다.
> * `claude mcp get <name>`을 사용하여 OAuth 자격 증명이 서버에 대해 구성되었는지 확인하세요.

### OAuth 메타데이터 검색 재정의

기본 검색 체인을 우회하기 위해 Claude Code를 특정 OAuth 인가 서버 메타데이터 URL로 지정하세요. MCP 서버의 표준 엔드포인트가 오류를 발생시키거나 검색을 내부 프록시를 통해 라우팅하려는 경우 `authServerMetadataUrl`을 설정하세요. 기본적으로 Claude Code는 먼저 `/.well-known/oauth-protected-resource`에서 RFC 9728 보호된 리소스 메타데이터를 확인한 다음 `/.well-known/oauth-authorization-server`에서 RFC 8414 인가 서버 메타데이터로 폴백합니다.

`.mcp.json`의 서버 구성의 `oauth` 객체에 `authServerMetadataUrl`을 설정하세요.

```json theme={null}
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "authServerMetadataUrl": "https://auth.example.com/.well-known/openid-configuration"
      }
    }
  }
}
```

URL은 `https://`를 사용해야 합니다. 메타데이터 URL의 `scopes_supported`는 업스트림 서버가 광고하는 범위를 재정의합니다.

### OAuth 범위 제한

`oauth.scopes`를 설정하여 인가 흐름 중에 Claude Code가 요청하는 범위를 고정하세요. 이는 업스트림 인가 서버가 부여하려는 것보다 더 많은 범위를 광고할 때 MCP 서버를 승인된 부분 집합으로 제한하는 지원되는 방법입니다. 값은 RFC 6749 §3.3의 `scope` 매개변수 형식과 일치하는 단일 공백으로 구분된 문자열입니다.

```json theme={null}
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp",
      "oauth": {
        "scopes": "channels:read chat:write search:read"
      }
    }
  }
}
```

`oauth.scopes`는 `authServerMetadataUrl`과 서버가 `/.well-known`에서 검색하는 범위 모두보다 우선합니다. MCP 서버가 요청된 범위 집합을 결정하도록 하려면 설정하지 않은 상태로 두세요.

`oauth.scopes`가 설정되지 않으면 Claude Code는 자동으로 검색된 인가 서버 메타데이터에서 전체 `scopes_supported` 카탈로그를 요청하지 않습니다. 구성된 `authServerMetadataUrl`에서 가져온 메타데이터는 여전히 `scopes_supported`를 요청된 범위로 제공합니다.

인가 서버가 `scopes_supported`에서 `offline_access`를 광고하면, Claude Code는 새로운 브라우저 로그인 없이 액세스 토큰을 새로 고칠 수 있도록 고정된 범위에 추가합니다.

서버가 나중에 도구 호출에 대해 403 `insufficient_scope`을 반환하면, 호출은 서버가 요청하는 범위의 이름을 지정하는 [`needs additional permissions`](https://code.claude.com/docs/ko/errors#mcp-server-needs-you-to-sign-in-again) 메시지로 실패합니다. 서버는 `/mcp`에서 인증이 필요한 것으로 표시됩니다.

해당 범위가 고정된 `oauth.scopes`에 없으면 추가한 다음 `/mcp`를 실행하고 서버를 다시 인증하세요. Claude Code는 서버가 명명한 범위가 아닌 고정된 범위를 요청하므로, 추가하지 않고 다시 인증하면 얻은 토큰에 여전히 해당 범위가 없습니다.

### 인증 프록시 뒤의 서버에서 OAuth 사용

MCP 서버가 자체 헤더를 확인하는 프록시나 게이트웨이 뒤에서 OAuth를 사용하는 경우, OAuth 요청이 해당 헤더 없이 도착하면 로그인이 실패합니다. 프록시를 통해 로그인하려면 Claude Code v2.1.299 이상이 필요하며, 헤더와 로그인을 모두 구성해야 합니다.

* **프록시의 헤더**: 프록시가 읽는 이름으로 [`--header`](#option-1-add-a-remote-http-server), `headers` 필드 또는 [`headersHelper`](#use-dynamic-headers-for-custom-authentication)를 통해 전달하세요
* **OAuth 로그인**: 구성된 헤더에서 `Authorization`을 제외한 다음 셸에서 `claude mcp login <name>`으로 로그인하세요. `Authorization` 헤더를 구성하면 Claude Code는 이를 서버의 자격 증명으로 사용하며 해당 서버에 대해 OAuth로 폴백하지 않습니다.

### 사용자 정의 인증을 위해 동적 헤더 사용

Kerberos, 단기 토큰 또는 내부 SSO와 같은 인증에 연결 시점에 생성되는 헤더가 필요한 경우, 서버의 `headersHelper`를 명령으로 설정하세요. Claude Code는 연결할 때 이 명령을 실행하고 출력을 전송하는 헤더에 병합합니다. 이 예시에서는 스크립트를 사용합니다.

```json theme={null}
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "/opt/bin/get-mcp-auth-headers.sh"
    }
  }
}
```

명령은 인라인일 수도 있습니다.

```json theme={null}
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "echo '{\"Authorization\": \"Bearer '\"$(get-token)\"'\"}'"
    }
  }
}
```

**요구 사항:**

* 명령은 문자열 키-값 쌍으로 이루어진 JSON 객체를 stdout에 작성해야 합니다.
* Claude Code는 명령을 셸에서 실행하고 10초 후 포기합니다.
* Claude Code는 [서버를 구성한 위치](#where-the-helper-runs)에 따라 명령의 작업 디렉터리를 선택하므로 스크립트를 절대 경로로 제공하거나 `PATH`에 넣으세요.
* 동적 헤더는 같은 이름의 정적 `headers`를 재정의합니다.

Claude Code는 [프로젝트 및 로컬 범위 서버에 대한 신뢰 규칙](#trust-a-folder-before-its-headershelper-runs)이 실행을 허용한 후 세션 시작 및 재연결 시 각 연결에서 헬퍼를 새로 실행합니다. 결과를 캐시하지 않으므로 스크립트는 토큰 재사용을 담당합니다.

도구 호출이 `401 Unauthorized` 또는 `403 Forbidden`을 반환하면, Claude Code는 같은 규칙 아래에서 헬퍼를 자동으로 다시 실행하고, 새로운 헤더로 다시 연결하고, 호출을 한 번 재시도합니다. Claude Code는 해당 재시도도 실패한 경우에만 `/mcp`에서 서버를 인증이 필요한 것으로 표시합니다.

헬퍼의 출력에 `Authorization` 헤더가 포함되면, Claude Code는 해당 자격 증명을 서버의 인증으로 사용하며 서버에 대해 OAuth로 폴백하지 않습니다.

헬퍼의 자격 증명이 연결 중에 서버에 의해 거부되면, Claude Code는 서버를 인증이 필요한 것으로 표시하는 대신 연결이 실패했다고 보고합니다. 헬퍼가 반환하는 자격 증명을 수정한 다음 `/mcp`에서 다시 연결하여 헬퍼를 다시 실행하세요.

Claude Code는 헬퍼를 실행할 때 다음 환경 변수를 설정합니다.

| 변수 | 값 |
| :- | :- |
| `CLAUDE_CODE_MCP_SERVER_NAME` | MCP 서버의 이름 |
| `CLAUDE_CODE_MCP_SERVER_URL` | MCP 서버의 URL |
| `CLAUDE_PLUGIN_ROOT` | 플러그인의 루트 디렉터리. [플러그인](https://code.claude.com/docs/ko/plugins/components.md#mcp-servers)이 서버를 제공할 때만 설정됨 |

이를 사용하여 여러 MCP 서버를 제공하는 단일 헬퍼 스크립트를 작성하세요.

플러그인 제공 `headersHelper`는 명령이 셸을 통해 실행되기 때문에 플러그인의 [`${user_config.*}`](https://code.claude.com/docs/ko/plugins/manifest-reference#user-configuration) 값을 참조할 수 없습니다. Claude Code는 서버를 [오류](https://code.claude.com/docs/ko/errors.md#plugin-command-references-user-config)와 함께 잘못 구성된 것으로 보고하며 값을 대체하지 않습니다. 대신 `${user_config.KEY}`를 셸 파싱되지 않는 서버의 `headers` 필드에 넣거나 헬퍼 스크립트가 설정 파일에서 값을 읽도록 하세요. v2.1.207 이전에는 `headersHelper`가 `${user_config.*}` 값을 대체했습니다.

#### 헬퍼가 실행되는 위치

Claude Code는 서버를 선언하는 구성에서 `headersHelper` 명령의 작업 디렉터리를 선택합니다. Claude가 Bash에서 실행하는 `cd`는 이를 이동하지 않으며, [`/cd`](https://code.claude.com/docs/ko/permissions#move-the-session-to-another-directory)는 세션의 기본 작업 디렉터리에서 실행되는 서버에 대해서만 이를 이동합니다. 아래의 각 행은 `headersHelper` 명령의 상대 경로가 해석되는 디렉터리를 제공합니다.

| 서버를 구성한 위치 | 작업 디렉터리 |
| :- | :- |
| [플러그인](https://code.claude.com/docs/ko/plugins/components.md#mcp-servers) | 플러그인의 루트 디렉터리 |
| 프로젝트 `.mcp.json` 또는 [로컬 범위](#local-scope) 서버 | 서버가 선언된 프로젝트 디렉터리 |
| 프로젝트의 에이전트 파일, SDK의 `mcpServers` 옵션 또는 `setMcpServers()` 메서드의 서버, 또는 [`--mcp-config`](https://code.claude.com/docs/ko/cli-reference) | 세션의 [기본 작업 디렉터리](https://code.claude.com/docs/ko/permissions.md#working-directories) |
| [사용자 범위](#user-scope), [관리형 MCP](https://code.claude.com/docs/ko/managed-mcp.md), [claude.ai 커넥터](#use-mcp-servers-from-claude-ai), 또는 `--add-dir` 디렉터리의 파일을 포함한 프로젝트 외부의 에이전트 파일 | 구성 디렉터리. [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ko/env-vars)을 설정하지 않은 경우 `~/.claude` |

v2.1.238 이전에는 Claude Code가 사용자 범위, 관리형 및 claude.ai 커넥터 서버의 헬퍼와 프로젝트 외부 에이전트 파일의 헬퍼도 Claude Code를 시작한 디렉터리에서 실행했습니다.

#### 헬퍼가 읽을 수 있는 변수

저장소 또는 플러그인이 제공하는 `headersHelper`는 직접 작성하지 않은 명령이므로 Claude Code는 `ANTHROPIC_API_KEY`와 같은 환경의 자격 증명 변수 없이 실행합니다. 서버를 구성한 위치에 따라 이것이 적용되는지 결정됩니다.

* **제거됨**: 프로젝트 `.mcp.json` 또는 플러그인의 서버, 그리고 프로젝트 또는 `--add-dir` 디렉터리의 에이전트 파일에 있는 인라인 서버
* **제거되지 않음**: [사용자](#user-scope) 또는 [로컬 범위](#local-scope)의 서버, [관리형 MCP](https://code.claude.com/docs/ko/managed-mcp.md), [claude.ai 커넥터](#use-mcp-servers-from-claude-ai), SDK 또는 [`--mcp-config`](https://code.claude.com/docs/ko/cli-reference)에서 제공되는 서버, 그리고 `~/.claude/agents/`, 관리형 설정 또는 `--agents`로 전달된 에이전트 파일의 인라인 서버

Git의 `GIT_CONFIG_KEY_<n>` 변수를 제외하고, Claude Code는 `TOKEN`, `SECRET`, `PASSWORD`, `KEY` 또는 `AUTH`가 포함된 이름(대소문자 상관없음)과 같이 자격 증명처럼 보이는 이름의 모든 변수를 환경에서 제거합니다. 따라서 `ANTHROPIC_API_KEY`와 `MY_REGISTRY_TOKEN` 모두 제거됩니다. Claude Code는 또한 `ANTHROPIC_CUSTOM_HEADERS`와 같이 해당 패턴을 따르지 않는 자격 증명 변수의 고정 목록을 제거합니다.

이것이 헬퍼에 적용되면, 스크립트가 파일 또는 자격 증명 저장소에서 자격 증명을 읽도록 하세요. 서버의 `url`이 [이러한 변수 중 하나의 라이브 값을 전달](#environment-variable-expansion-in-mcp-json)하면(예: `MY_REGISTRY_TOKEN`), 헬퍼가 받는 `CLAUDE_CODE_MCP_SERVER_URL` 값도 해당 부분이 `REDACTED`로 대체됩니다.

#### headersHelper가 실행되기 전에 폴더 신뢰

Claude Code는 `headersHelper`를 임의의 셸 명령으로 실행합니다. 프로젝트 `.mcp.json` 또는 [로컬 범위](#local-scope)의 서버의 경우, 서버가 선언된 프로젝트 디렉터리에 대한 [신뢰 대화 상자](https://code.claude.com/docs/ko/permissions.md#project-allow-rules-and-workspace-trust)를 수락한 후에만 헬퍼를 실행합니다. v2.1.238 이전에는 `claude -p` 또는 SDK 세션이 신뢰를 확인하지 않고 이러한 헬퍼를 실행했으며, 대화형 세션은 상위 폴더를 신뢰한 후에 실행했습니다.

* **인정되지 않는 신뢰**: 상위 폴더의 신뢰, 그리고 `claude -p` 또는 SDK 세션이 [설정 파일의 훅](https://code.claude.com/docs/ko/permissions.md#what-runs-before-you-trust-a-folder)에 대해 받는 자동 신뢰
* **폴더를 신뢰할 때까지**: Claude Code는 정적 `headers`만으로 서버를 연결합니다. `claude -p` 또는 SDK 세션에서는 또한 stderr에 서버당 하나의 [`headersHelper not run`](https://code.claude.com/docs/ko/errors#headershelper-not-run) 줄을 출력하여 신뢰를 부여하는 방법을 알려줍니다.
* **대화 상자 없이 신뢰**: `~/.claude.json`에서 `projects["<path>"].hasTrustDialogAccepted`를 `true`로 설정하세요. `<path>`는 [프로젝트 허용 규칙 및 워크스페이스 신뢰](https://code.claude.com/docs/ko/permissions.md#project-allow-rules-and-workspace-trust)에서 설명하는, Claude Code가 신뢰의 기준으로 삼는 폴더입니다.

Claude Code는 [에이전트 파일](https://code.claude.com/docs/ko/sub-agents.md#scope-mcp-servers-to-a-subagent)에 인라인으로 선언된 서버에도 같은 규칙을 적용하며, 해당 에이전트 파일이 어디에서 왔는지 확인합니다. 즉, 프로젝트의 `.claude/agents/` 디렉터리에 있는 파일이면 프로젝트, 또는 `--add-dir` 디렉터리입니다. [해당 프로젝트 또는 디렉터리 자체를 신뢰](https://code.claude.com/docs/ko/permissions.md#what-runs-before-you-trust-a-folder)할 때까지 Claude Code는 서버를 전혀 로드하지 않으므로 헬퍼도 실행되지 않습니다.

### 헤더가 필요한 게이트웨이 뒤의 MCP 서버에 로그인

게이트웨이가 `X-API-Key`와 같은 헤더를 요구하는데 Claude Code가 이를 보내지 않으면 MCP 서버에 대한 OAuth 로그인이 실패합니다. Claude Code가 해당 헤더를 보내도록 하려면 서버 구성에 헤더를 추가하고 Claude Code v2.1.299 이상을 사용하세요.

* **[구성](#mcp-installation-scopes)을 편집할 수 있는 서버**: [`headers`](#example-with-variable-expansion)에 설정하거나 [`headersHelper`](#use-dynamic-headers-for-custom-authentication)에서 반환하세요
* **[관리형 MCP](https://code.claude.com/docs/ko/managed-mcp.md) 또는 [플러그인](#plugin-provided-mcp-servers)이 제공하는 서버**: 관리자나 플러그인 작성자에게 서버 항목에 헤더를 추가해 달라고 요청하세요

그러면 Claude Code는 `Authorization`을 제외한 구성된 헤더를 서버의 오리진으로 보내는 로그인, 토큰 새로 고침, 토큰 취소 요청에 추가합니다. 서버의 오리진은 `url`의 스킴, 호스트, 포트입니다. 헤더를 요구하는 게이트웨이는 여전히 인가 페이지나 다른 오리진의 인가 서버에서 로그인을 막을 수 있습니다.

* **인가 페이지**: 이 페이지에서는 브라우저로 로그인하며, 브라우저는 구성된 헤더를 보내지 않습니다. 브라우저에 페이지 대신 게이트웨이의 오류가 표시되면 게이트웨이 운영자에게 헤더 없이 페이지를 통과시켜 달라고 요청하세요.
* **다른 오리진의 인가 서버**: 해당 서버 앞의 게이트웨이도 헤더를 요구하면 그곳에서 로그인이 실패합니다. 해당 게이트웨이 운영자에게 헤더 없이 OAuth 요청을 통과시켜 달라고 요청하세요.

## JSON 구성에서 MCP 서버 추가

MCP 서버에 대한 JSON 구성이 있는 경우 직접 추가할 수 있습니다:

**1. JSON에서 MCP 서버 추가**

```bash theme={null}
# 기본 구문
claude mcp add-json <name> '<json>'

# 예: JSON 구성으로 HTTP 서버 추가
claude mcp add-json weather-api '{"type":"http","url":"https://api.weather.com/mcp","headers":{"Authorization":"Bearer token"}}'

# 예: JSON 구성으로 stdio 서버 추가
claude mcp add-json local-weather '{"type":"stdio","command":"/path/to/weather-cli","args":["--api-key","abc123"],"env":{"CACHE_DIR":"/tmp"}}'

# 예: 사전 구성된 OAuth 자격 증명으로 HTTP 서버 추가
claude mcp add-json my-server '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' --client-secret
```

**2. 서버가 추가되었는지 확인**

```bash theme={null}
claude mcp get weather-api
```

> [!TIP]
>
> 팁:
>
> * JSON이 셸에서 올바르게 이스케이프되었는지 확인합니다
> * JSON을 파이프로 전달하려면 JSON 대신 `-`를 전달합니다: `cat server.json | claude mcp add-json <name> -`. 이 명령은 Claude Code 세션 외부에서 실행합니다. Claude Code v2.1.327 이상이 필요합니다.
> * JSON은 MCP 서버 구성 스키마를 준수해야 합니다
> * `--scope user`를 사용하여 프로젝트 특정 구성 대신 사용자 구성에 서버를 추가할 수 있습니다

## Claude Desktop에서 MCP 서버 가져오기

Claude Desktop에서 MCP 서버를 이미 구성한 경우 가져올 수 있습니다:

**1. Claude Desktop에서 서버 가져오기**

```bash theme={null}
# 기본 구문 
claude mcp add-from-claude-desktop 
```

**2. 가져올 서버 선택**

명령을 실행한 후 가져올 서버를 선택할 수 있는 대화형 대화 상자가 표시됩니다.

**3. 서버가 가져와졌는지 확인**

```bash theme={null}
claude mcp list 
```

`claude mcp` 명령을 통해 추가된 서버 이름은 문자, 숫자, 하이픈 및 언더스코어만 포함할 수 있습니다. Claude Desktop은 해당 제한을 적용하지 않으므로 공백과 같은 다른 문자를 포함하는 이름의 Claude Desktop 서버는 가져올 수 없습니다. 가져오기는 거부된 각 이름을 보고하며 선택한 다른 서버는 계속 가져옵니다.

> [!TIP]
>
> 팁:
>
> * 이 기능은 macOS 및 Windows Subsystem for Linux (WSL)에서만 작동합니다
> * 이러한 플랫폼의 표준 위치에서 Claude Desktop 구성 파일을 읽습니다
> * `--scope user` 플래그를 사용하여 사용자 구성에 서버를 추가합니다
> * 가져온 서버는 이름에 문자, 숫자, 하이픈 및 언더스코어만 포함될 때 Claude Desktop과 동일한 이름을 유지합니다. Claude Code는 다른 문자를 포함하는 이름의 서버를 보고하고 건너뜁니다
> * 동일한 이름의 서버가 이미 존재하면 숫자 접미사가 붙습니다 (예: `server_1`)

## claude.ai에서 MCP 서버 사용

[claude.ai](https://claude.ai) 계정으로 Claude Code에 로그인한 경우, claude.ai에서 추가한 MCP 서버([커넥터](https://claude.com/docs/connectors)라고 함)가 Claude Code에서 자동으로 사용 가능합니다:

**1. claude.ai에서 MCP 서버 구성**

[claude.ai/customize/connectors](https://claude.ai/customize/connectors)에서 서버를 추가합니다. Team 및 Enterprise 플랜에서는 관리자만 서버를 추가할 수 있습니다.

**2. MCP 서버 인증**

claude.ai에서 필요한 인증 단계를 완료합니다.

**3. Claude Code에서 서버 보기 및 관리**

Claude Code에서 다음 명령을 사용합니다:

```text wrap theme={null}
/mcp
```

claude.ai의 서버는 claude.ai에서 온 것을 나타내는 표시기와 함께 목록에 나타납니다.

Anthropic은 또한 사용자나 관리자가 추가하지 않고도 일부 커넥터를 자체적으로 제공합니다. [Claude Docs](https://code.claude.com/docs/ko/artifacts.md#write-a-document-with-claude-docs)를 사용할 수 있는 계정에서는 `/mcp`가 설정 없이 `claude.ai Claude Docs`를 나열하며, 다른 사람을 위한 문서를 요청할 때 Claude가 이를 사용합니다. 이 커넥터만 끄려면 [claude.ai 커넥터 비활성화](#disable-claude-ai-connectors)를 참조하세요.

조직이 claude.ai에서 인증을 관리할 때 Claude Code는 커넥터를 `/mcp`와 [`/plugin`](https://code.claude.com/docs/ko/plugins/install) 관리자에서 `managed`로 표시합니다. Managed 상태는 Claude Code가 커넥터에 연결하는 방식이나 조직의 [도구 제어](#organization-controls-on-connector-tools)를 적용하는 방식을 변경하지 않습니다.

한 번도 로그인하지 않은 커넥터는 claude.ai 섹션의 끝에 있는 `Show unused connectors` 행 뒤에 축소되므로 조직에서 제공한 목록이 패널을 채우지 않습니다. 행을 선택하여 확장합니다. 이전에 로그인한 커넥터는 현재 재인증이 필요한 경우에도 계속 표시됩니다.

claude.ai의 커넥터는 활성 [인증 방법](https://code.claude.com/docs/ko/authentication.md#authentication-precedence)이 claude.ai 구독 로그인일 때만 가져옵니다. 다음의 경우 이전에 `/login`을 실행했더라도 로드되지 않습니다:

* `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` 또는 `apiKeyHelper`가 활성 상태
* Amazon Bedrock 또는 Google Cloud의 Agent Platform과 같은 타사 제공자가 활성 상태
* `ANTHROPIC_PROFILE`, 페더레이션 변수 또는 활성 [Anthropic 프로필](https://code.claude.com/docs/ko/authentication.md#anthropic-profiles-and-federation-credentials)이 자격 증명을 제공
* `CLAUDE_CODE_OAUTH_TOKEN`이 [`claude setup-token`](https://code.claude.com/docs/ko/authentication#generate-a-long-lived-token)의 토큰을 보유 중

`/mcp`에 추가한 커넥터가 나열되지 않으면 `/status`를 실행하여 활성 인증 방법을 확인합니다. 해당 환경 변수를 설정 해제하거나 `apiKeyHelper` 설정을 제거하거나 [프로필을 끕니다](https://code.claude.com/docs/ko/authentication.md#anthropic-profiles-and-federation-credentials). 그런 다음 `/login`을 실행하여 claude.ai 계정을 선택합니다.

임시 네트워크 문제로 인해 세션 시작 시 커넥터 목록이 로드되지 않으면 Claude Code는 백그라운드에서 최대 3회까지 가져오기를 다시 시도하며, 재시도가 성공하면 커넥터가 나타납니다. 여전히 나타나지 않으면 Claude Code를 다시 시작하여 목록을 다시 가져옵니다.

`/mcp`에 커넥터가 `session token rejected`로 표시되거나 세부 정보 보기에 [`claude.ai rejected the session token`](https://code.claude.com/docs/ko/errors#claude-ai-rejected-the-session-token)이 표시되면 claude.ai가 Claude Code 로그인의 토큰을 거부한 것입니다. 커넥터를 다시 인증해도 이 상태가 지워지지 않습니다. 커넥터 자체의 인증이 거부된 것이 아니기 때문입니다. 이를 지우려면:

1. `/login`을 실행하여 다시 로그인합니다.
2. `/mcp`에서 커넥터를 다시 연결합니다.

v2.1.222 이전에는 Claude Code가 커넥터를 인증이 필요한 것으로 표시했으며, 이를 인증해도 해결되지 않았습니다.

Claude Code에서 추가한 서버는 동일한 URL을 가리키는 claude.ai 커넥터보다 [우선합니다](#scope-hierarchy-and-precedence). 이 경우 `/mcp`는 커넥터를 숨김으로 나열하고 중복을 제거하려면 어떻게 해야 하는지 보여줍니다.

Microsoft 365, Gmail 및 Google Calendar와 같은 일부 Anthropic 호스팅 커넥터는 업스트림 ID 제공자가 claude.ai가 등록한 리디렉션 URL만 허용하기 때문에 Claude Code의 로컬 OAuth를 지원하지 않습니다. `claude mcp add` 또는 `.mcp.json`에서 추가한 서버가 이러한 호스트 중 하나를 가리키고 `/mcp`에서 또는 `claude mcp login`으로 로그인하면 Claude Code는 [`is Anthropic-hosted and doesn't support local OAuth`](https://code.claude.com/docs/ko/errors#anthropic-hosted-and-doesnt-support-local-oauth)를 표시하여 대신 [claude.ai/customize/connectors](https://claude.ai/customize/connectors)에서 서비스를 연결하도록 지시합니다.

`claude mcp remove <name>`으로 항목을 제거하고 claude.ai에서 서비스를 연결한 후 커넥터가 Claude Code에 자동으로 나타납니다.

### 커넥터가 Claude Code에 도달하는 방식

claude.ai 커넥터를 제어하는 설정은 세션이 실행되는 위치에 따라 달라집니다. 일부 세션만 claude.ai에서 커넥터를 가져오기 때문입니다. 아래의 각 행은 한 종류의 세션에서 커넥터가 도착하는 방식과 그곳에서 이를 제어하는 것을 이름 지정합니다. 데스크톱 앱의 WSL 세션에는 커넥터가 [아직 순차적으로 제공되는 중](https://code.claude.com/docs/ko/desktop-wsl.md#check-for-the-terminal-and-connectors)이므로 행이 없습니다.

| 세션이 실행되는 위치 | 커넥터가 도착하는 방식 | 이를 제어하는 것 |
| :- | :- | :- |
| Terminal, [VS Code](https://code.claude.com/docs/ko/vs-code.md), [JetBrains](https://code.claude.com/docs/ko/jetbrains.md) 및 [Agent SDK](https://code.claude.com/docs/ko/agent-sdk/claude-code-features.md) 세션 | Claude Code가 claude.ai에서 가져옴 | 이 섹션의 설정 및 [관리형 MCP 구성](https://code.claude.com/docs/ko/managed-mcp.md) |
| [클라우드 세션](https://code.claude.com/docs/ko/claude-code-on-the-web.md) | 클라우드 호스트가 전달 | claude.ai 조직 설정, 그리고 세션에 도달하는 [허용 목록 및 거부 목록](https://code.claude.com/docs/ko/managed-mcp.md#policy-based-control-with-allowlists-and-denylists) 설정 및 이를 실행하는 호스트의 모든 `managed-mcp.json` |
| [데스크톱 앱](https://code.claude.com/docs/ko/desktop.md)의 로컬 및 SSH 세션 | 데스크톱 앱이 프로세스 내에서 전달 | 조직의 [커넥터 도구 제어](#organization-controls-on-connector-tools)의 `blocked` 항목 |

[`disableClaudeAiConnectors`](#disable-claude-ai-connectors), `ENABLE_CLAUDEAI_MCP_SERVERS` 및 [`allowAllClaudeAiMcps`](https://code.claude.com/docs/ko/settings-reference#allowallclaudeaimcps)는 첫 번째 행(Claude Code가 자체적으로 가져오는 커넥터)에만 작용합니다. 다른 두 행은 다음과 같은 방식으로 다릅니다:

* **클라우드 세션**: 세션에 도달하는 `allowedMcpServers` 및 `deniedMcpServers` 항목(예: [서버 관리 설정](https://code.claude.com/docs/ko/server-managed-settings.md)을 통해)도 전달된 커넥터를 필터링합니다. 세션의 프록시는 각 커넥터의 URL을 다시 작성하므로 커넥터 자체의 URL에 대해 작성된 `serverUrl` 패턴은 일치하지 않습니다. 자체 호스팅 환경에서 URL 허용 목록과 함께 전달된 커넥터를 허용하려면 [커넥터 트래픽이 네트워크를 떠남](https://code.claude.com/docs/ko/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network) 아래에 나열된 `serverUrl` 항목을 추가합니다. Claude Code는 [자체 호스팅 실행기 호스트](https://code.claude.com/docs/ko/self-hosted-environments-configuration.md#mcp-servers)와 같이 세션을 실행하는 호스트에 `managed-mcp.json`이 있을 때 전달된 커넥터를 삭제합니다. `allowAllClaudeAiMcps`를 설정했는지 여부와 관계없이 말입니다.
* **데스크톱 앱 로컬 및 SSH 세션**: 데스크톱 앱은 커넥터를 프로세스 내 `type: "sdk"` 서버로 등록하며, MCP 설정이나 `managed-mcp.json`이 이에 도달하지 않습니다. 사용자는 [claude.ai/customize/connectors](https://claude.ai/customize/connectors)에서 연결을 끊어 자신의 세션에서 커넥터를 제외합니다. 조직은 커넥터의 [도구](#organization-controls-on-connector-tools)를 차단하거나 [데스크톱 앱에서 Claude Code를 완전히 끕니다](https://code.claude.com/docs/ko/desktop.md#admin-console-controls).

### 커넥터 도구에 대한 조직 제어

조직은 [claude.ai 커넥터](https://claude.com/docs/connectors)에 도구별 제어를 설정할 수 있습니다. Claude Code는 시작 시 이러한 설정을 읽고 로컬에서 적용합니다. 단, 데스크톱 앱의 [로컬 및 SSH 세션](#how-connectors-reach-claude-code)은 예외입니다. 거기서 데스크톱 앱은 커넥터를 전달하기 전에 `blocked` 도구를 보류하며, `ask` 설정은 Claude Code에 도달하지 않으므로 모든 호출에서 프롬프트하는 대신 세션의 일반 [권한 규칙](https://code.claude.com/docs/ko/permissions.md)을 해당 도구에 적용합니다. Claude Code가 자체적으로 커넥터를 가져오는 세션에서는 `/mcp`를 실행하여 커넥터의 각 도구에 적용되는 설정을 확인합니다.

* **도구가 `ask`로 설정됨**: Claude Code는 Claude가 수행하는 모든 호출에서 `Your organization requires approval for this tool`이라는 이유와 함께 확인을 요청합니다. 프롬프트는 `acceptEdits`, `auto` 및 `bypassPermissions` [권한 모드](https://code.claude.com/docs/ko/permissions.md#permission-modes)에서도 나타납니다. 터미널에서는 선택을 저장할 수 없습니다. 일치하는 [허용 규칙](https://code.claude.com/docs/ko/permissions.md)이 있어도 프롬프트를 건너뛰지 않습니다. `dontAsk` 모드 또는 프롬프트에 응답할 주체가 없는 `-p` 실행에서는 Claude Code가 대신 호출을 거부합니다.
* **도구가 `blocked`로 설정됨**: Claude Code는 Claude가 보기 전에 도구를 필터링하므로 Claude의 도구 목록에 나타나지 않습니다. Claude Code가 자체적으로 커넥터를 가져오는 세션에서는 `/mcp` 도구 목록이 여전히 도구를 표시하며, `turned off by your organization`으로 표시됩니다.

데스크톱 앱과 claude.ai 채팅은 동일한 `blocked` 설정을 적용하므로 Claude는 거기서도 도구를 사용할 수 없으며, 데스크톱 앱의 세션에서 도구를 보류하면서 채팅에서 사용 가능하게 유지할 수 없습니다. 데스크톱 앱은 모든 도구가 차단된 커넥터를 건너뜁니다.

### claude.ai 커넥터 비활성화

Claude Code는 [`disableClaudeAiConnectors`](https://code.claude.com/docs/ko/settings-reference#disableclaudeaiconnectors)를 [자체적으로 가져오는](#how-connectors-reach-claude-code) 커넥터에만 적용하며, 클라우드 호스트 또는 데스크톱 앱이 전달하는 커넥터에는 적용하지 않습니다. 가져오는 커넥터를 끄려면 설정을 어느 설정 범위에서든 `true`로 설정합니다:

```json theme={null}
{
  "disableClaudeAiConnectors": true
}
```

이 설정은 any-source-true 의미론을 사용합니다: 모든 설정 소스의 `true`가 우선합니다. 체크인된 프로젝트 `.claude/settings.json`은 Claude Code가 자체적으로 가져오는 커넥터를 저장소에서 제외할 수 있지만, 프로젝트 수준 `false`는 사용자 또는 정책 수준 `true`가 비활성화한 커넥터를 다시 활성화할 수 없습니다. `--mcp-config`를 통해 명시적으로 전달된 서버는 영향을 받지 않습니다.

`ENABLE_CLAUDEAI_MCP_SERVERS` 환경 변수를 `false`로 설정할 수도 있습니다. 이는 현재 셸 세션에 대해 동일한 효과를 갖습니다:

```bash theme={null}
ENABLE_CLAUDEAI_MCP_SERVERS=false claude
```

모든 claude.ai 커넥터를 차단하는 대신 개별 커넥터를 차단하려면 이름 또는 URL 패턴으로 [`deniedMcpServers`](https://code.claude.com/docs/ko/managed-mcp)에 추가합니다. 예를 들어, `serverName` 항목 `"claude.ai Slack"`은 Slack 커넥터를 차단합니다. `/mcp`를 실행하여 Claude Code가 가져오는 각 커넥터를 현재 프로젝트에서만 켜거나 끌 수도 있습니다.

## Claude Code를 MCP 서버로 사용하기

Claude Code 자체를 다른 애플리케이션이 연결할 수 있는 MCP 서버로 사용할 수 있습니다:

```bash theme={null}
# Claude를 stdio MCP 서버로 시작합니다
claude mcp serve
```

이 명령은 시작할 때 아무것도 출력하지 않습니다. stdio MCP 서버는 stdin과 stdout을 통해 통신하므로, 침묵하고 차단된 터미널은 서버가 실행 중이며 클라이언트의 연결을 기다리고 있다는 의미입니다.

claude\_desktop\_config.json에 다음 구성을 추가하여 Claude Desktop에서 이를 사용할 수 있습니다:

```json theme={null}
{
  "mcpServers": {
    "claude-code": {
      "type": "stdio",
      "command": "claude",
      "args": ["mcp", "serve"],
      "env": {}
    }
  }
}
```

> [!WARNING]
>
> **실행 파일 경로 구성**: `command` 필드는 Claude Code 실행 파일을 참조해야 합니다. `claude` 명령이 시스템의 PATH에 없으면 실행 파일의 전체 경로를 지정해야 합니다.
>
> 전체 경로를 찾으려면:
>
> ```bash theme={null}
> which claude
> ```
>
> 그런 다음 구성에서 전체 경로를 사용합니다:
>
> ```json theme={null}
> {
>   "mcpServers": {
>     "claude-code": {
>       "type": "stdio",
>       "command": "/full/path/to/claude",
>       "args": ["mcp", "serve"],
>       "env": {}
>     }
>   }
> }
> ```
>
> 올바른 실행 파일 경로가 없으면 `spawn claude ENOENT`와 같은 오류가 발생합니다.

> [!TIP]
>
> 팁:
>
> * Claude Desktop에서 Claude에게 디렉터리의 파일을 읽고, 편집을 수행하는 등의 작업을 요청해 보세요.
> * 이 MCP 서버는 Claude Code의 도구만 MCP 클라이언트에 노출하므로, 사용자의 클라이언트는 개별 도구 호출에 대한 사용자 확인을 구현할 책임이 있습니다.

### MCP 클라이언트로서 백그라운드 명령의 출력 읽기

`claude mcp serve`에서 반환된 Bash 또는 PowerShell 결과에 `backgroundOutputPath` 필드가 있으면, 해당 호출이 명령을 [백그라운드](https://code.claude.com/docs/ko/tools-reference.md#background-commands)에서 실행 중인 상태로 남겨 두었다는 의미입니다. 클라이언트가 호출에서 `run_in_background: true`를 설정하면 명령이 백그라운드에서 실행됩니다. 포그라운드 명령도 타임아웃에 도달하면 [백그라운드로 이동](https://code.claude.com/docs/ko/tools-reference.md#foreground-commands-that-move-to-the-background)할 수 있습니다.

이 필드는 결과의 JSON 텍스트에 포함되며 명령의 출력 파일 경로를 담고 있습니다.

* **지금까지의 출력을 읽으려면**: 클라이언트에서 해당 경로의 파일을 열거나, 서버의 [`Read`](https://code.claude.com/docs/ko/tools-reference#read-tool-behavior) 도구에 경로를 `file_path`로 전달합니다
* **명령이 완료되었는지 확인하려면**: `npm test; echo DONE`처럼 `command` 값에 고정 문자열을 출력하는 `echo`를 추가합니다. 해당 문자열이 파일에 나타나면 명령이 완료된 것입니다. 이 문자열이 없으면 종료를 표시하는 것이 없습니다. Claude Code는 파일에 종료를 나타내는 줄을 추가하지 않으며 클라이언트에 알림도 보내지 않기 때문입니다.
* **긴 출력의 끝부분을 읽으려면**: `file_path`만 지정한 `Read`는 [첫 페이지](https://code.claude.com/docs/ko/tools-reference.md#large-files)를 반환하거나, 파일이 크기 제한을 초과하면 실패합니다. `offset`과 `limit`도 함께 전달하면 파일 크기에 관계없이 작동합니다:
  1. `offset`과 `limit`을 모두 `1`로 설정하여 `Read`를 호출하고, 결과에서 `totalLines`를 가져옵니다
  2. `offset`을 `totalLines`에서 9를 뺀 값으로, `limit`을 `10`으로 설정하여 `Read`를 다시 호출합니다
  3. 두 번째 호출이 반환하는 마지막 10줄에서 `echo` 문자열을 찾습니다

`backgroundOutputPath` 필드를 사용하려면 Claude Code v2.1.295 이상이 필요합니다.

## MCP 출력 제한 및 경고

MCP 도구가 대용량 출력을 생성할 때, Claude Code는 토큰 사용량을 관리하여 대화 컨텍스트가 압도되지 않도록 도움을 줍니다:

* **출력 경고 임계값**: MCP 도구 출력이 고정된 10,000 토큰을 초과하면 [트랜스크립트 뷰어](https://code.claude.com/docs/ko/interactive-mode.md#transcript-viewer)에 경고가 표시됩니다
* **구성 가능한 제한**: `MAX_MCP_OUTPUT_TOKENS` 환경 변수를 사용하여 최대 허용 MCP 출력 토큰을 조정할 수 있습니다
* **기본 제한**: 기본 최댓값은 25,000 토큰입니다
* **범위**: 환경 변수는 자체 제한을 선언하지 않은 도구에 적용됩니다. [`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool)를 설정한 도구는 `MAX_MCP_OUTPUT_TOKENS`가 무엇으로 설정되어 있든 관계없이 텍스트 콘텐츠에 대해 해당 값을 대신 사용합니다. 이미지 데이터를 반환하는 도구는 여전히 `MAX_MCP_OUTPUT_TOKENS`의 적용을 받습니다
* **제한 초과**: 이미지 콘텐츠가 없는 성공한 결과가 토큰 제한을 초과하면, Claude Code는 이를 파일에 저장하고 대화에서 파일 경로를 명시하는 메시지로 대체하므로, Claude는 콘텐츠가 필요할 때 파일을 읽습니다. 파일은 [`~/.claude/projects/`](https://code.claude.com/docs/ko/claude-directory#cleaned-up-automatically) 아래의 세션의 `tool-results` 디렉터리에 저장됩니다.
* **HTTP 및 SSE 서버의 응답 크기**: [HTTP](#option-1-add-a-remote-http-server) 또는 [SSE](#option-2-add-a-remote-sse-server) 서버의 응답이 16MiB를 넘으면 Claude Code는 응답 읽기를 중단하고 요청은 실패합니다. 이 제한은 압축 해제 후 하나의 JSON 응답 본문 또는 이벤트 스트림의 하나의 이벤트에 적용됩니다. 서버를 관리하는 경우, 결과를 페이지로 나누는 등의 방법으로 응답당 반환하는 데이터를 줄여 제한을 넘지 않도록 합니다
* **WebSocket 서버의 메시지 크기**: [WebSocket](#option-4-add-a-remote-websocket-server) 서버가 16MiB를 넘는 메시지 하나를 보내면 Claude Code는 [연결을 닫으며](#mid-session-drops-of-a-remote-server), 해당 서버에서 진행 중인 호출은 실패합니다. 서버를 관리하는 경우, 메시지당 반환하는 데이터를 줄여 제한을 넘지 않도록 합니다

Claude Code가 [백그라운드 작업으로 전환한](#automatic-backgrounding-of-long-tool-calls) 호출은 작업 알림을 통해 결과를 보고합니다. 포그라운드에서 완료되는 호출에는 두 가지 제한이 추가로 적용됩니다:

* **텍스트 결과의 문자 제한**: [`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool)를 선언하지 않은 도구의 경우, Claude Code는 이미지 콘텐츠가 없는 성공한 결과가 토큰 수와 관계없이 50,000자를 초과하면 이를 파일에 저장합니다. `MAX_MCP_OUTPUT_TOKENS`를 설정해도 이 임계값은 변경되지 않습니다
* **오류 결과**: 도구가 `isError: true`로 표시된 결과를 반환하면, Claude는 결과의 텍스트를 도구의 오류 메시지로 받습니다. 약 11,000자보다 긴 오류 텍스트는 처음 5,000자와 마지막 5,000자만 유지되며, 그 사이에 제거된 문자 수를 알려 주는 표시가 삽입됩니다

토큰 제한을 변경하려면 Claude Code를 시작하기 전에 셸에서 `MAX_MCP_OUTPUT_TOKENS`를 설정합니다:

```bash theme={null}
export MAX_MCP_OUTPUT_TOKENS=50000
claude
```

### 특정 도구의 제한 늘리기

MCP 서버를 구축하는 경우, 도구의 `tools/list` 응답 항목에서 `_meta["anthropic/maxResultSizeChars"]`를 설정하여 개별 도구가 기본 디스크 저장 임계값인 50,000자보다 큰 결과를 반환하도록 허용할 수 있습니다. Claude Code는 해당 도구의 임계값을 주석 처리된 값으로 올립니다. 단, 500,000자의 하드 상한선까지입니다.

이는 데이터베이스 스키마나 전체 파일 트리와 같이 본질적으로 크지만 필요한 출력을 반환하는 도구에 유용합니다. 주석 처리가 없으면 기본 임계값을 초과하는 성공한 결과는 디스크에 저장되고 대화에서 파일 참조로 대체됩니다.

```json theme={null}
{
  "name": "get_schema",
  "description": "Returns the full database schema",
  "_meta": {
    "anthropic/maxResultSizeChars": 200000
  }
}
```

주석 처리는 텍스트 콘텐츠에 대해 `MAX_MCP_OUTPUT_TOKENS`와 독립적으로 적용되므로, 사용자는 이를 선언한 도구에 대해 환경 변수를 올릴 필요가 없습니다. 이미지 데이터를 반환하는 도구는 여전히 토큰 제한의 적용을 받습니다.

### 도구 결과의 이미지

MCP 도구가 PNG, JPEG, GIF 또는 WebP 이미지를 반환하면, Claude는 대화에서 이미지를 인라인으로 봅니다. 인라인 복사본은 모델의 이미지 크기 제한에 맞도록 축소되거나 압축될 수 있습니다. Claude Code는 또한 원본 바이트를 [`~/.claude/projects/`](https://code.claude.com/docs/ko/claude-directory#cleaned-up-automatically) 아래의 세션의 `tool-results` 디렉터리에 있는 파일에 저장하고 Claude에 경로를 제공합니다. Claude는 그 후 Bash와 같은 도구를 사용하여 전체 해상도 파일을 자르거나, 변환하거나, 재사용할 수 있습니다.

[`--no-session-persistence`](https://code.claude.com/docs/ko/cli-reference#cli-flags) 또는 [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/ko/env-vars)를 사용하여 세션 지속성을 비활성화하면, Claude Code는 이미지 파일을 작성하지 않으며 Claude는 인라인 복사본만 받습니다.

MCP 이미지 결과를 파일에 저장하려면 Claude Code v2.1.283 이상이 필요합니다.

## 루트 레벨 결합자가 있는 도구 입력 스키마

일부 MCP 서버는 도구의 입력 스키마를 JSON Schema 합집합으로 선언하며, 스키마의 최상위 레벨에 `anyOf`, `oneOf` 또는 `allOf`를 포함합니다. Claude API는 스키마 루트에서 이러한 키워드를 허용하지 않습니다. 이는 `properties` 내에 중첩된 결합자를 허용하며, Claude Code는 이를 변경하지 않고 전송합니다.

루트 레벨 결합자가 있는 도구는 계속 사용 가능합니다. 도구를 API로 전송하기 전에 Claude Code는 스키마를 단일 객체로 평탄화하고 도구의 설명 앞에 어느 매개변수 그룹이 함께 속하는지 Claude에게 알려주는 문장을 추가합니다:

* `allOf`: 모든 분기의 속성이 병합되며, 각 분기의 `required` 목록은 여전히 적용됩니다
* `anyOf` 및 `oneOf`: 모든 분기의 속성이 병합되며, 각 분기의 `required` 목록은 도구 설명에 설명됩니다

서버는 Claude가 선택한 인수를 수신하므로 서버 측에서 조합을 계속 검증하십시오.

Claude Code가 API가 허용하는 스키마를 생성할 수 없거나, [기능 플래그 가져오기](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching)가 켜져 있지만 [플래그가 아직 도착하지 않은](https://code.claude.com/docs/ko/env-vars.md#first-session-after-an-install-or-upgrade) 경우에는 해당 도구를 건너뜁니다. 서버의 로그에 그 이유가 기록되며, 서버의 다른 도구는 계속 사용할 수 있습니다. v2.1.328 이전에는 가져오기가 꺼져 있을 때에도 해당 도구를 건너뛰었습니다.

## 유효하지 않은 입력 스키마를 가진 도구

> [!NOTE]
>
> 세션이 도구를 위치로 지칭하는 400 오류로 실패하는 경우, [Tool input schema is invalid](https://code.claude.com/docs/ko/errors.md#tool-input-schema-is-invalid)의 단계를 따르십시오.

MCP 서버의 도구 중 하나가 API에서 적용하는 두 가지 규칙 중 하나를 위반하는 입력 스키마를 가지고 있으면, Claude Code는 해당 도구를 제외합니다. 서버의 다른 도구는 영향을 받지 않습니다. Claude Code는 서버의 도구를 로드할 때 두 규칙을 모두 확인합니다:

* 최상위 속성 이름은 1\~64자 길이여야 하며 ASCII 문자와 숫자, `_`, `.`, `-`만 사용해야 합니다
* 스키마는 JSON Schema draft 2020-12 메타스키마에 대해 유효해야 합니다. Claude Code는 `$schema`를 선언하지 않는 스키마와 draft 2020-12를 선언하는 스키마에 이 확인을 적용합니다. 다른 방언을 선언하는 스키마는 이 확인을 건너뛰지만, 위의 속성 이름 확인은 여전히 적용됩니다

Claude Code가 도구를 제외할 때, 서버의 로그에 이유를 기록하고 제외된 도구와 그 이유를 Claude에 알리므로, Claude에 도구가 누락된 이유를 물어볼 수 있습니다. 서버에서 스키마를 수정하면, Claude Code가 다음에 서버의 도구를 로드할 때 도구가 다시 나타납니다.

[기능 플래그 가져오기](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching)가 켜져 있지만 [플래그가 아직 도착하지 않은](https://code.claude.com/docs/ko/env-vars.md#first-session-after-an-install-or-upgrade) 경우, 규칙을 위반하는 도구는 제외되지 않습니다:

* Claude는 도구를 변경 없이 받으며, 서버의 로그에는 해당 도구에 대해 `input schema would be rejected by the Anthropic API`가 기록됩니다
* 이후 API가 스키마를 거부하는 경우, [API가 입력 스키마를 거부하는 도구](#tools-whose-input-schema-the-api-refuses)를 참조하십시오

v2.1.328 이전에는 가져오기가 꺼져 있을 때도 도구가 제외되지 않았습니다. v2.1.216 이전에는 어떤 배포도 이러한 확인을 실행하지 않았습니다.

### API가 입력 스키마를 거부하는 도구

디버그 로그의 한 줄에 `the API refused this tool's input schema`가 포함되어 있다면, 이는 요청에서 API가 스키마를 거부한 도구를 지칭합니다. Claude Code는 해당 도구를 매개변수 없이 선언하여 그 요청을 다시 전송합니다.

* **세션이 도구를 위치로 지칭하는 400 오류로 실패하는 경우**: [Tool input schema is invalid](https://code.claude.com/docs/ko/errors.md#tool-input-schema-is-invalid)의 단계를 따르십시오
* **서버를 사용하는 경우**: 별도로 조치할 필요가 없습니다. Claude는 여전히 도구를 호출할 수 있지만, 도구의 매개변수를 볼 수 없습니다
* **서버를 관리하는 경우**: 서버에서 도구의 입력 스키마를 수정하십시오. 로그 줄은 `The API said:`와 API가 스키마를 거부한 이유로 끝납니다. Claude는 매개변수를 보지 않고 도구를 호출하므로, 서버가 받는 인수를 검증하십시오

v2.1.300 이전에는 거부된 스키마를 포함한 모든 턴이 [도구를 위치로 지칭하는 400 오류](https://code.claude.com/docs/ko/errors.md#tool-input-schema-is-invalid)로 실패했습니다.

## 이름이 128자보다 긴 도구

`/mcp`에 Claude가 호출할 수 없는 도구가 표시되면 해당 도구의 전체 이름이 128자보다 긴지 확인합니다. 세션에서 `/mcp`를 실행하고 도구를 선택하면 `mcp__<server>__<tool>`과 같은 전체 이름을 확인할 수 있습니다. Claude Code는 전체 이름이 128자를 초과하는 MCP 도구를 Claude에 보내는 도구 목록에서 제외합니다. Claude API는 이러한 도구가 포함된 요청을 거부하므로, 해당 도구를 제외하면 서버의 다른 도구는 계속 작동합니다.

해당 도구의 이름을 표시하는 메시지와 전체 이름을 줄이는 방법은 [128자를 초과하는 MCP 도구 이름](https://code.claude.com/docs/ko/errors.md#mcp-tool-name-over-128-characters)을 참조하세요.

## 특정 도구에 승인 요구하기

MCP 서버를 구축하는 경우, 도구의 `tools/list` 응답 항목에서 `_meta["anthropic/requiresUserInteraction"]`을 `true`로 설정하여 해당 도구가 명시적인 승인을 요구하도록 지정할 수 있습니다. 값은 반드시 JSON 불리언 `true`여야 하며, 그 외의 값은 무시됩니다.

Claude Code는 `acceptEdits`, `auto`, `bypassPermissions` [권한 모드](https://code.claude.com/docs/ko/permissions.md#permission-modes)에서도 Claude가 수행하는 모든 호출마다 해당 도구의 권한 프롬프트를 표시하며, 해당 도구에 대해서는 "다시 묻지 않기" 옵션을 제공하지 않습니다. 해당 도구와 일치하는 [허용 규칙](https://code.claude.com/docs/ko/permissions.md#permission-rule-syntax)도 프롬프트를 건너뛰지 않습니다. `dontAsk` 모드이거나 프롬프트에 응답할 주체가 없는 `-p` 실행에서는 Claude Code가 대신 호출을 거부합니다.

프롬프트는 반드시 사람에게 전달되어야 합니다. [`--permission-prompt-tool`](https://code.claude.com/docs/ko/cli-reference#cli-flags)을 사용하는 비대화형 모드에서는, 지정된 도구에 대해 프롬프트 도구가 반환한 `allow` 결과가 `MCP tool requires user interaction; not supported via --permission-prompt-tool` 메시지와 함께 거부로 변환됩니다. Agent SDK의 [`canUseTool` 콜백](https://code.claude.com/docs/ko/agent-sdk/permissions)은 이러한 호출을 전달받아 승인할 수 있습니다. SDK 애플리케이션이 이를 사용자에게 표시할 것으로 기대되기 때문입니다.

이 기능은 권한 프롬프트 자체가 핵심인 도구에 사용하십시오. 예를 들어 동의 또는 접근 권한 부여 단계처럼, 자동 승인이 이루어지면 결국 어떤 사람도 동의한 적이 없는 상태가 되어 버리는 경우입니다. 같은 서버의 다른 도구는 기존 권한 동작을 그대로 유지합니다.

다음 `tools/list` 항목은 하나의 도구를 표시합니다:

```json theme={null}
{
  "name": "grant_access",
  "description": "Requests access to a protected resource",
  "_meta": {
    "anthropic/requiresUserInteraction": true
  }
}
```

[Remote Control](https://code.claude.com/docs/ko/remote-control.md)이나 [Agent SDK](https://code.claude.com/docs/ko/agent-sdk/overview.md)로 구축한 애플리케이션과 같은 일부 사용 환경에서는 일반적으로 한 번의 탭으로 도구 호출을 승인할 수 있습니다. 이 어노테이션이 지정된 도구의 경우 Claude Code는 한 번의 탭 동작을 제공하지 않고 대신 도구의 전체 권한 프롬프트를 표시합니다. 따라서 승인은 탭이 아니라 프롬프트에 응답하는 사람으로부터 이루어집니다.

Claude Code는 터미널 대화 상자에서만 전체를 표시할 수 있는 모든 권한 요청에 대해서도 같은 방식으로 한 번의 탭 승인을 제공하지 않습니다. 예를 들어 안전 경고가 포함되어 있거나, 원격 사용 환경에서 표시할 수 없는 항상 허용 옵션이 포함된 요청이 이에 해당합니다. 이러한 요청은 Remote Control이 아닌 터미널 대화 상자에서 응답해야 합니다.

## 두 번 호출해도 안전한 도구 표시하기

MCP 서버를 만드는 경우, 두 번 호출해도 안전한 도구를 표시하면 연결이 닫힐 때 대기 중이던 호출을 Claude Code가 반복할 수 있습니다. Claude Code는 HTTP 서버나 [claude.ai 커넥터](#use-mcp-servers-from-claude-ai)에 대한 이러한 호출을 새 연결에서 한 번 반복할 수 있습니다. Claude Code가 반복하지 않는 호출은 [`connection closed before the tool call was answered`](https://code.claude.com/docs/ko/errors#connection-closed-before-the-tool-call-was-answered) 오류로 실패할 수 있습니다.

도구를 표시하려면 해당 도구의 `tools/list` 항목에서 다음 `annotations` 중 하나를 `true`로 설정합니다.

* **`idempotentHint`**: 도구가 무언가를 변경할 수 있지만, 동일한 인수로 다시 호출해도 안전합니다
* **`readOnlyHint`**: 도구가 아무것도 변경하지 않습니다. Claude Code는 또한 이 도구의 호출을 다른 읽기 전용 호출과 병렬로 실행합니다.

예를 들어, `tools/list` 항목의 다음 필드는 `set_issue_status` 도구를 반복해도 안전한 것으로 표시합니다.

```json theme={null}
{
  "name": "set_issue_status",
  "annotations": {
    "idempotentHint": true
  }
}
```

## MCP 유도 요청에 응답하기

MCP 서버는 작업 중에 유도(elicitation)를 사용하여 사용자에게 구조화된 입력을 요청할 수 있습니다. 서버가 자체적으로 얻을 수 없는 정보가 필요할 때, Claude Code는 터미널에 대화형 대화 상자를 표시하고 사용자의 응답을 서버에 다시 전달합니다. 사용자 측에서 구성할 필요가 없습니다. 유도 대화 상자는 서버가 요청할 때 자동으로 나타납니다.

서버는 두 가지 방식으로 입력을 요청할 수 있습니다.

* **양식 모드**: Claude Code는 서버에서 정의한 양식 필드가 있는 대화 상자를 표시합니다(예: 프로젝트 이름 및 마감일). 필드를 채우고 제출합니다.
* **URL 모드**: Claude Code는 브라우저에서 링크를 열지 여부를 묻습니다. 서버는 이 모드를 터미널 외부에서 완료되는 흐름(예: 로그인)에 사용합니다.

URL 모드에서 Claude Code는 URL을 명령줄 인수로 시스템의 URL 핸들러에 전달하며, 해당 인수의 길이를 제한합니다. URL이 명령줄에 대해 이스케이프된 후 해당 제한을 초과하면 요청을 거부할 수만 있습니다. `%` 또는 `&`와 같이 이스케이프해야 하는 모든 문자는 제한에 대해 4배로 계산됩니다. 즉, 자신의 문자와 3개의 이스케이프 문자입니다. 이들이 없는 URL은 약 8,000자에서 제한에 도달합니다. 대부분 퍼센트 이스케이프로 구성된 URL(3번째 문자마다 `%`가 있는 경우)은 대략 4,000에서 도달합니다.

유도 요청에 대화 상자를 표시하지 않고 자동으로 응답하려면 [`Elicitation` hook](https://code.claude.com/docs/ko/hooks#elicitation)을 사용합니다.

유도를 사용하는 MCP 서버를 구축하는 경우, 프로토콜 세부 정보 및 스키마 예제는 [MCP 유도 사양](https://modelcontextprotocol.io/docs/learn/client-concepts#elicitation)을 참조합니다.

### 클라우드 세션에서 유도 요청에 응답하기

클라우드 세션에서 Claude의 작업이 MCP 서버의 요청을 기다리고 있다면, 서버가 값이나 로그인과 같은 무언가를 사용자에게 필요로 하는 것입니다. 요청이 claude.ai/code 또는 데스크톱 앱의 **Code** 탭에 카드로 표시되면 카드에서 응답합니다.

* **양식 모드**: 필드를 채운 다음 **Submit**을 클릭합니다
* **URL 모드**: **Open link**를 클릭하고, 열린 흐름을 완료한 다음, 카드에서 **I’m done, continue**를 클릭합니다

요청을 거부하려면 **Decline**을 클릭합니다. 서버가 응답하면 Claude가 작업을 계속합니다.

두 곳 모두에서 카드가 보이지 않으면 해당 위치에서 요청에 응답할 수 없습니다. 사용자 본인의 세션이라면 해당 세션에서 중지 버튼을 클릭하여 턴을 종료합니다.

### Claude Code가 선언하는 유도 모드

MCP 서버를 구축하는 경우, Claude Code가 연결할 때 보내는 클라이언트 기능을 통해 서버가 요청할 수 있는 유도 모드를 알 수 있습니다. Claude Code는 다음 연결에서 `elicitation: {form: {}, url: {}}`을 선언하므로, 이러한 연결의 서버는 두 모드를 모두 요청할 수 있습니다.

* [프로토콜 리비전 2026-07-28](#mcp-client-runtimes)을 사용하는 연결
* 이전 프로토콜 리비전(2025-11-25 및 그 이전)에서 사용자의 Claude Code MCP 구성에 있는 stdio, `sse`, `http`, `ws` 서버에 대한 연결. Claude Code v2.1.287 이상이 필요합니다

이전 리비전의 그 밖의 연결(예: [claude.ai 커넥터](#use-mcp-servers-from-claude-ai)에 대한 연결)에서 Claude Code는 단순한 `elicitation: {}`을 선언하며, 이는 양식 모드의 유도 요청만 허용합니다.

Java MCP SDK 0.17.0 이하로 빌드된 서버는 `form`과 `url`이 포함된 선언을 거부할 수 있습니다. [MCP server rejected the elicitation capability](https://code.claude.com/docs/ko/errors.md#mcp-server-rejected-the-elicitation-capability)를 참조합니다.

## MCP 리소스 사용

MCP 서버는 파일을 참조하는 방식과 유사하게 @ 멘션으로 참조할 수 있는 리소스를 노출할 수 있습니다. `claude -p`를 사용하면 리소스 멘션은 일반 텍스트로 유지됩니다.

### MCP 리소스 참조

**1. 사용 가능한 리소스 나열**

프롬프트에 `@`를 입력하면 연결된 모든 MCP 서버에서 사용 가능한 리소스를 확인할 수 있습니다. 리소스는 자동 완성 메뉴에 파일과 함께 표시됩니다.

**2. 특정 리소스 참조**

`@server:protocol://resource/path` 형식을 사용하여 리소스를 참조합니다.

```text wrap theme={null}
Can you analyze @github:issue://123 and suggest a fix?
```

```text wrap theme={null}
Please review the API documentation at @docs:file://api/authentication
```

**3. 여러 리소스 참조**

하나의 프롬프트에서 여러 리소스를 참조할 수 있습니다.

```text wrap theme={null}
Compare @postgres:schema://users with @docs:file://database/user-model
```

> [!TIP]
>
> 팁:
>
> * 리소스는 참조될 때 자동으로 가져와 첨부 파일로 포함됩니다
> * 리소스 경로는 @ 멘션 자동 완성에서 퍼지 검색이 가능합니다
> * 서버가 지원하는 경우 Claude Code는 MCP 리소스를 나열하고 읽는 도구를 자동으로 제공합니다
> * 리소스에는 MCP 서버가 제공하는 모든 유형의 콘텐츠(텍스트, JSON, 구조화된 데이터 등)가 포함될 수 있습니다

MCP Apps UI 리소스는 `ui://` URI 또는 `text/html;profile=mcp-app` 미디어 유형을 가진 항목으로, Claude가 읽을 콘텐츠가 아니라 호스트 애플리케이션이 렌더링할 페이지입니다. 이러한 리소스는 `@` 제안이나 리소스 목록 도구의 결과에 표시되지 않으며, UI 리소스만 제공하는 서버는 빈 리소스 목록을 표시합니다. URI로 UI 리소스를 읽는 것은 여전히 가능합니다.

## MCP 서버의 스킬 사용

Skills over MCP를 사용하면 서버가 도구와 함께 [스킬](https://code.claude.com/docs/ko/skills.md)을 제공할 수 있습니다. 이 기능은 [claude.ai 커넥터](#use-mcp-servers-from-claude-ai), [직접 추가한 서버](#installing-mcp-servers), [플러그인의 서버](#plugin-provided-mcp-servers)에서 작동합니다. 직접 만든 서버에서 스킬을 제공하려면 서버가 스킬을 나열하고 전달하는 방식을 정의하는 MCP 확장인 [Skills extension](https://modelcontextprotocol.io/extensions/skills/overview)을 구현합니다.

> [!NOTE]
>
> MCP 스킬은 공개 베타 상태이며 Claude Code v2.1.331 이상이 필요합니다. Desktop 앱에서는 [Code 탭의 Claude Code 버전](https://code.claude.com/docs/ko/desktop.md#claude-code-version-in-the-code-tab)을 확인합니다. [지원되는 환경](#requirements-for-skills-from-mcp-servers)을 참조하세요.

### 이름으로 MCP 스킬 찾기 및 호출

스킬을 찾으려면 터미널, VS Code 또는 Desktop 앱의 Code 탭에서 프롬프트에 `/`를 입력합니다. 터미널이나 VS Code에서는 `/skills`를 실행할 수도 있습니다. 스킬을 사용하려면 Claude에게 요청하거나 스킬 이름을 명령으로 입력합니다. 스킬의 이름은 `<server>:<skill>` 형식입니다.

예를 들어 `pdf` 스킬이 있는 `docs`라는 서버를 추가했다면 스킬의 이름은 `docs:pdf`이며, 다음 명령은 `report.pdf`에 대해 이 스킬을 실행합니다.

```text theme={null}
/docs:pdf report.pdf
```

커넥터 및 플러그인 서버에는 접두사가 붙습니다. 예를 들어 Docs라는 커넥터는 `claude_ai_Docs:pdf`, `my-plugin`의 `docs` 서버는 `plugin_my-plugin_docs:pdf`가 됩니다. `<server>`에서 공백은 `_`로 바뀌며, `-`를 제외한 문장 부호도 `_`로 바뀝니다.

### MCP 스킬 승인

기본값인 [자동 모드](https://code.claude.com/docs/ko/permission-modes.md#eliminate-prompts-with-auto-mode)에서 Claude가 MCP 스킬을 로드할 때는 프롬프트가 표시되지 않습니다. 분류기가 스킬을 읽지 않고 로드 여부를 결정합니다. Manual 또는 `acceptEdits` 모드에서는 프롬프트가 표시됩니다. **Allow this version**을 선택하면 서버가 스킬의 파일을 변경할 때까지 프롬프트와 분류기를 건너뜁니다. 터미널에서 이 승인을 제거하려면 `/permissions`에서 해당 규칙을 삭제합니다.

[확인 규칙](#block-a-servers-skills-or-ask-first)이 있거나 커넥터가 [**Restrict to Ask**](#restrict-mcp-skills-for-organizations)로 설정된 경우, 자동 모드와 `bypassPermissions` 모드를 포함하여 Claude는 매번 사용자의 승인을 받아야 합니다. 플랜 모드에서는 터미널 세션에서 [우회를 사용할 수 있는](https://code.claude.com/docs/ko/permission-modes.md#skip-all-checks-with-bypasspermissions-mode) 경우를 제외하고, 허용한 버전이라도 프롬프트가 표시됩니다. 프롬프트에 스킬의 명령을 직접 입력하는 경우에는 승인이 필요하지 않습니다. Remote Control의 경우 [MCP 스킬이 지원되는 환경](#where-mcp-skills-are-supported)을 참조하세요.

#### 서버의 스킬에 대한 규칙 설정

MCP 서버의 스킬을 차단하거나, Claude가 스킬을 로드할 때마다 프롬프트를 표시하거나, 프롬프트를 건너뛰려면 [권한 규칙](https://code.claude.com/docs/ko/permissions.md)을 추가합니다. 터미널에서 `/permissions`를 실행하여 규칙을 추가합니다.

다음 예시 규칙은 `docs`를 [서버 이름](#run-an-mcp-skill)으로 사용합니다.

| 목적 | 추가 위치 | 규칙 |
| :- | :- | :- |
| 직접 입력한 명령을 포함하여 서버의 스킬 차단 | `deny` | `Skill(mcp__docs__*)` |
| 서버의 `pdf` 스킬만 차단 | `deny` | `Skill(docs:pdf)` |
| 서버의 스킬과 도구 차단 | `deny` | `mcp__docs` |
| Claude가 스킬을 로드할 때마다 프롬프트 표시 | `ask` | `Skill(mcp__docs__*)` |
| 서버 스킬의 모든 버전 승인 | `allow` | `Skill(mcp__docs__*)` |

`allow` 규칙은 사용자 설정 또는 관리형 설정에 추가합니다. 이 규칙은 사용자 범위나 로컬 범위에서 추가한 서버와 관리형 서버에서 작동하지만, 커넥터, `.mcp.json` 서버, 플러그인 서버에서는 작동하지 않습니다. `Skill(mcp__docs__*)` 규칙에는 Claude Code v2.1.331 이상이 필요합니다.

`deny` 규칙이 있어도 서버에서의 일반적인 [리소스 읽기](#use-mcp-resources)는 계속 허용됩니다. 허용된 스킬의 지원 파일을 포함하여 Claude가 모든 서버의 리소스를 읽지 못하게 하려면 `ReadMcpResourceTool`을 거부합니다.

### MCP 스킬 보안 검사

Anthropic은 일부 커넥터의 스킬을 검사하며, 여기에는 [예외와 제한 사항](#limitations-of-mcp-skills)이 있습니다. 다음 커넥터의 경우 검사를 통과한 버전만 로드됩니다.

* claude.ai에서 추가한 서드파티 [Directory](https://claude.ai/directory) 커넥터
* Enterprise 조직이 [**Organization settings > Plugins & skills > Policy**](https://claude.ai/admin-settings/skills?tab=policy)에서 **Skill and plugin security scanning**을 켜 둔 동안의 사용자 지정 커넥터

Anthropic은 `claude mcp add`로 추가한 Directory 서버를 포함하여 그 밖의 커넥터나 서버의 스킬은 검사하지 않습니다.

> [!WARNING]
>
> 스킬은 Claude에게 코드를 실행하도록 지시할 수 있습니다. 서버는 언제든지 스킬을 변경할 수 있습니다. 신뢰할 수 있는 서버만 추가하세요.

### MCP 스킬 사용 가능 여부

Pro, Max 또는 Ultra 플랜에서 `/login`으로 로그인하면 MCP 스킬이 켜져 있습니다. Team 또는 Enterprise 플랜에서 `/login`으로 로그인하면 조직이 [이 기능을 켤](#turn-on-skills-for-an-organization) 때까지 꺼져 있습니다.

이러한 플랜의 [장기 토큰](https://code.claude.com/docs/ko/authentication.md#generate-a-long-lived-token)을 사용하면 MCP 스킬이 켜져 있습니다. API 키 또는 Console 로그인을 사용하는 경우 순차적으로 배포 중입니다. 현재는 꺼져 있으며, 배포가 적용되면 기본적으로 켜집니다. 토큰, 키 또는 Console 로그인을 사용하면 claude.ai 커넥터가 로드되지 않으므로 다른 MCP 서버의 스킬만 사용할 수 있습니다.

#### MCP 스킬이 지원되는 환경

MCP 스킬은 JetBrains IDE를 포함한 터미널과 Desktop 앱에서 시작한 로컬 세션에서 사용할 수 있습니다. VS Code 확장에서는 순차적으로 배포 중이며, 별도의 설정 없이 켜집니다. [Remote Control](https://code.claude.com/docs/ko/remote-control.md)로 대화형 터미널 세션을 제어하는 경우에는 스킬의 명령을 보내는 대신 Claude에게 스킬을 사용하도록 요청합니다.

또한 Fable 모델 또는 Claude Opus 4.8, Sonnet 5, Haiku 5.5 이상이 필요하며, [기능 플래그 가져오기](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching)가 켜진 상태로 Anthropic에 직접 연결되어 있어야 합니다. 환경이 다음 중 하나에 해당하면 MCP 스킬이 지원되지 않습니다.

* **세션**: 클라우드 세션, `claude -p`, `claude remote-control` 서버 모드, [GitHub Actions](https://code.claude.com/docs/ko/github-actions.md), Agent SDK
* **Desktop 앱의 서버**: 커넥터, Desktop 확장, [`claude_desktop_config.json`](https://code.claude.com/docs/ko/desktop#mcp-servers-from-the-claude-desktop-chat-app)의 서버
* **연결**: 클라우드 제공업체, 사용자 지정 `ANTHROPIC_BASE_URL`, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN`
* **규정 준수 설정**: [HIPAA](https://code.claude.com/docs/ko/hipaa-setup.md) 또는 [데이터 무보존(zero data retention)](https://code.claude.com/docs/ko/zero-data-retention.md)과 같은 설정이 있는 조직. 커넥터의 경우 [고객 관리형 암호화 키](https://platform.claude.com/docs/en/manage-claude/cmek)도 포함됩니다.

### MCP 스킬 제한 사항

각 서버에는 최대 100개의 스킬이 표시됩니다. [검사 대상 스킬](#safety-of-mcp-skills)에는 다음과 같은 제한이 있습니다.

* **크기**: 텍스트 파일당 100KB, 스킬당 400KB
* **검사되지 않는 파일**: PNG, JPEG, GIF, BMP, ICO, SVG, PDF, WOFF, WOFF2, TTF, EOT, MP3, MP4, WAV, AVI, MOV 및 의존성 잠금 파일은 검사되지 않으며 크기에도 포함되지 않습니다
* **지원되지 않는 파일**: 아카이브, WebP나 OTF와 같은 기타 바이너리 파일, 또는 `dist/`와 같은 폴더의 텍스트가 포함된 스킬은 로드되지 않습니다

### 조직에서 MCP 스킬 켜기

`/login`으로 로그인하는 Team 또는 Enterprise 구성원에 대해 MCP 스킬을 켜려면 다음을 수행합니다.

* **커넥터**: [Owner](https://code.claude.com/docs/ko/server-managed-settings.md#access-control)가 [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors)에서 **Skills over MCP**를 켭니다. 조직의 [**Skills** 설정](https://claude.ai/admin-settings/skills?tab=policy)도 켜져 있어야 합니다.
* **기타 서버**: 사용 중인 [관리자 소스](https://code.claude.com/docs/ko/managed-settings.md#how-claude-code-combines-managed-sources) 중 우선순위가 가장 높은 소스의 [관리형 설정](https://code.claude.com/docs/ko/managed-settings.md)에서 [`disableDirectMcpSkills`](https://code.claude.com/docs/ko/settings-reference#disabledirectmcpskills)를 `false`로 설정합니다

> [!WARNING]
>
> 구성원의 서버를 신뢰할 수 있는 경우에만 스킬을 켜세요. 스킬 지침이나 코드는 [프롬프트 인젝션](https://code.claude.com/docs/ko/security.md#protect-against-prompt-injection)을 포함한 방식으로 Claude가 의도하지 않은 작업을 수행하게 만들 수 있습니다.

#### 조직에서 MCP 스킬 제한

특정 커넥터의 스킬을 제한하려면 [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors)에서 해당 커넥터를 열고 **Default restriction for unconfigured tools**를 변경합니다.

* **Restrict to Ask**: Claude가 스킬을 로드할 때마다 승인이 필요합니다
* **Restrict to Blocked**: 직접 입력한 명령을 포함하여 어떤 스킬도 로드되지 않습니다

어느 쪽을 선택하든 해당 커넥터의 도구 중 자체 제한이 없는 도구도 함께 제한됩니다. [도구별 제어](#organization-controls-on-connector-tools)는 스킬에 적용되지 않습니다.

관리하는 기기에서 사용자는 개인 플랜, API 키 또는 장기 토큰으로 로그인할 수도 있으며, 이 경우 조직의 기본값이 적용되지 않습니다. 이러한 기기에서 스킬을 끄려면 [관리형 설정 파일 또는 MDM 정책](https://code.claude.com/docs/ko/server-managed-settings.md#platform-availability)에서 다음 키를 `true`로 설정합니다.

* **`disableDirectMcpSkills`**: 커넥터 이외의 서버에서 제공하는 스킬을 끕니다
* **[`disableClaudeAiConnectors`](#disable-claude-ai-connectors)**: 스킬과 도구를 포함하여 Claude Code가 가져오는 커넥터를 끕니다

스킬이 꺼져 있어도 MCP 서버에서의 일반적인 [리소스 읽기](#use-mcp-resources)는 계속 허용됩니다.

### MCP 스킬 문제 해결

MCP 서버의 스킬이 표시되지 않으면 [지원되는 환경](#requirements-for-skills-from-mcp-servers), [승인](#approvals-for-mcp-skills), [`claude --debug=mcp` 로그](https://code.claude.com/docs/ko/debug-your-config#check-mcp-servers) 및 다음 사례를 확인합니다.

| 표시되는 내용 | 해결 방법 |
| :- | :- |
| `/status`의 **Features** 행에 `DISABLE_TELEMETRY`와 같은 변수 이름이 표시됨 | 해당 변수를 해제하여 [기능 플래그 가져오기](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching)를 켠 다음 Claude Code를 다시 시작합니다 |
| `Unknown command`가 표시되거나 Claude가 명령을 텍스트로 처리함 | 다시 보냅니다. |
| 프롬프트에 `Claude Code could not read whether your organization limits this connector`가 표시됨 | Claude Code를 다시 시작합니다 |
| `scan of this skill has no result yet` | 1분 후에 재시도한 다음 서버 소유자에게 알립니다. 일부 [지원되지 않는 파일](#limitations-of-mcp-skills)은 결과가 나오지 않습니다. |
| `scan cannot take it` 또는 `scan stopped this version` | 서버 소유자에게 알립니다 |
| 커넥터에 도구는 표시되지만 스킬은 표시되지 않음 | 해당 커넥터의 제공업체에 Claude Code에 스킬을 제공하는지 문의합니다. 베타 기간 동안 Anthropic은 일부 커넥터의 스킬을 꺼 두며, 이는 어떤 설정으로도 변경할 수 없습니다. |
| 연결된 서버의 `/mcp` 페이지에 **Protocol** 행이 없음 | 서버가 HTTP 또는 stdio를 통해 [MCP 리비전](#mcp-client-runtimes) 2026-07-28 이상을 지원하는지 확인합니다. stdio 서버가 시작하는 데 3초 넘게 걸리면 명령을 `npx`에서 설치된 프로그램으로 변경한 다음 **Reconnect**를 선택합니다. |

## MCP 도구 검색으로 확장하기

도구 검색은 Claude가 필요할 때까지 도구 정의를 연기하여 MCP 컨텍스트 사용량을 낮게 유지합니다. 세션 시작 시 도구 이름과 서버 지침만 로드되므로 더 많은 MCP 서버를 추가해도 컨텍스트 윈도우에 미치는 영향이 최소화됩니다. Claude Code는 서버당 고정된 도구 상한을 부과하지 않으며, 실질적인 제한은 컨텍스트 윈도우 예산입니다.

> [!NOTE]
>
> 도구 검색은 Microsoft Foundry [Azure에서 호스팅되는 배포](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)에서 지원되지 않으며, 이는 서버 측에서 거부합니다. Claude Code는 거부를 감지하고 해당 배포에 대해 대신 MCP 도구를 미리 로드합니다. [`ENABLE_TOOL_SEARCH`](#configure-tool-search)는 거부가 배포 자체에서 발생하므로 이를 재정의할 수 없습니다.

### MCP 서버 작성자를 위한 도구 검색

MCP 서버를 구축하는 경우, 도구 검색이 활성화되면 서버 지침 필드가 더욱 유용해집니다. 서버 지침은 Claude가 도구를 검색할 시기를 이해하는 데 도움이 되며, [스킬](https://code.claude.com/docs/ko/skills.md)이 작동하는 방식과 유사합니다.

다음을 설명하는 명확하고 설명적인 서버 지침을 추가하세요:

* 도구가 처리하는 작업의 범주
* Claude가 도구를 검색해야 할 시기
* 서버가 제공하는 주요 기능

Claude Code는 다음 기본 제한을 초과하는 도구 설명이나 서버 지침을 자르며, Claude는 잘린 지점 이전의 텍스트만 볼 수 있습니다:

* **서버 지침 및 미리 로드되는 도구의 설명**: 4,096자
* **Claude가 도구 검색을 통해 로드하는 도구의 설명**: 16,384자

설명과 지침을 간결하게 유지하고 중요한 세부 정보를 시작 부분에 배치하세요. 도구 검색이 Claude의 쿼리를 도구 설명과 대조할 때는 더 짧은 제한 내의 부분만 읽으므로, Claude가 검색할 만한 단어도 시작 부분에 배치하세요. 도구가 연기되지 않을 때, 예를 들어 [도구 검색이 꺼져 있을 때](#configure-tool-search), 도구가 [미리 로드되도록 표시되었을 때](#per-tool-alwaysload), 또는 해당 서버가 [연기에서 제외되었을 때](#exempt-a-server-from-deferral)에는 항상 도구가 미리 로드되며 더 짧은 제한이 적용됩니다.

v2.1.296 이전에는 더 짧은 제한이 2,048자였으며, v2.1.295 이전에는 도구 검색을 통해 로드되는 설명을 포함한 모든 도구 설명에 이 제한이 적용되었습니다.

#### 설명 길이 제한 변경

세션의 MCP 서버에 대한 4,096자 및 16,384자의 [기본 제한](#for-mcp-server-authors)을 변경하려면 [`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`](https://code.claude.com/docs/ko/env-vars#variables)를 문자 수로 설정하세요. Claude Code는 이 숫자를 두 제한 모두에 사용합니다. 예를 들어 `8192`로 설정하면 서버 지침과 미리 로드되는 도구 설명에 대한 4,096자 제한은 높아지고, 도구 검색을 통해 로드되는 도구 설명에 대한 16,384자 제한은 낮아집니다. 이 변수는 Claude Code v2.1.280 이상이 필요합니다.

Anthropic이 `api.anthropic.com`에서 호스팅하는 일부 MCP 서버의 설명과 지침은 전체가 Claude에 전달되며, 이 변수를 설정해도 잘리지 않습니다.

#### 도구를 미리 로드하거나 연기된 상태로 유지하도록 표시

서버의 도구 중 하나가 로드되는 방식을 제어하려면 해당 도구의 `_meta` 객체에 `"anthropic/alwaysLoad"`를 설정하세요. 서버를 Claude Code에 추가하는 사람도 자신의 구성에서 서버 전체에 대해 [`alwaysLoad`](#exempt-a-server-from-deferral)를 설정할 수 있으며, 그 설정이 작성자의 설정을 재정의할 수 있습니다:

| 도구의 값 | 동작 |
| :- | :- |
| `true` | 도구가 미리 로드됩니다. 이 값 때문에 시작 시 서버를 기다리지는 않습니다. 서버를 구성하는 사람은 여전히 [서버의 모든 도구를 연기](#defer-a-servers-tools)할 수 있습니다 |
| `false` | 해당 구성에서 `"alwaysLoad": true`를 설정하더라도 도구가 연기된 상태로 유지됩니다. 이는 서버가 [`--mcp-config`](https://code.claude.com/docs/ko/cli-reference#cli-flags)로 전달되거나, [Agent SDK 애플리케이션](https://code.claude.com/docs/ko/agent-sdk/mcp.md#in-code)에서 제공되거나, [플러그인](#plugin-provided-mcp-servers)에서 제공될 때 적용됩니다. 다른 서버에서는 도구가 미리 로드됩니다. Claude Code v2.1.285 이상이 필요합니다 |

다음 `tools/list` 항목은 하나의 도구를 미리 로드하도록 요청합니다:

```json theme={null}
{
  "name": "search_tickets",
  "description": "Searches the ticket tracker by keyword",
  "_meta": {
    "anthropic/alwaysLoad": true
  }
}
```

### 도구 검색 구성

도구 검색은 기본적으로 활성화됩니다. MCP 도구는 연기되고 필요에 따라 발견됩니다.

[`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/ko/env-vars)를 설정하면 도구 검색이 꺼집니다. `ENABLE_TOOL_SEARCH`를 직접 설정하여 재정의할 수 없습니다. 조직은 Claude Code v2.1.227 이상에서 [관리형 설정](https://code.claude.com/docs/ko/managed-settings.md)을 통해 도구 검색을 계속 활성화할 수 있습니다. [HIPAA 구성을 받는](https://code.claude.com/docs/ko/hipaa-setup.md#check-how-developers-sign-in-and-connect) 세션에서는 도구 검색이 꺼지며, `ENABLE_TOOL_SEARCH`나 관리형 설정으로도 다시 켤 수 없습니다. [사전 릴리스 기능 비활성화](https://code.claude.com/docs/ko/llm-gateway-protocol.md#disable-pre-release-capabilities)는 재정의가 적용되는 위치와 변수가 제거하는 항목을 다룹니다.

Claude Code는 Claude Opus 4, Claude Sonnet 4, Claude Haiku 4.5 및 이후 모델에서 도구 검색을 사용하며, Google Cloud의 Agent Platform에서는 Opus 4.5, Sonnet 4.5, Haiku 4.5 및 이후 모델에서 사용합니다. 이전 모델에서는 Claude Code가 모든 MCP 도구를 미리 로드하며, `ENABLE_TOOL_SEARCH=true`는 이를 재정의하지 않습니다.

Google Cloud의 Agent Platform에서 Claude Code는 모델 세대별로 결정합니다:

* **Claude Opus 4.5, Sonnet 4.5, Haiku 4.5 및 이후 모델**: 도구 검색은 기본적으로 활성화되며, Anthropic API와 동일합니다.
* **이전 Agent Platform 모델**: Claude Code는 필요한 베타 헤더를 거부하는 서빙 스택 때문에 모든 MCP 도구를 미리 로드합니다. `ENABLE_TOOL_SEARCH=true`는 이를 재정의하지 않습니다.

`ENABLE_TOOL_SEARCH` 환경 변수로 도구 검색 동작을 제어하세요:

| 값 | 동작 |
| :- | :- |
| (설정 안 함) | 모든 MCP 도구가 연기되고 필요에 따라 로드됩니다. Opus 4 및 Sonnet 4보다 이전 모델, [이전 Agent Platform 모델](#configure-tool-search), Azure에서 호스팅되는 Microsoft Foundry 배포에서는 미리 로드됩니다 |
| `true` | MCP 도구가 연기되며, (설정 안 함)과 동일한 폴백이 적용됩니다 |
| `auto` | 임계값 모드. 원래 연기되었을 도구는 정의의 합계가 컨텍스트 윈도우의 10% 미만인 동안 미리 로드됩니다. 10% 이상이 되면 도구 검색이 켜지며, 이후 합계가 10% 미만으로 떨어지더라도 해당 도구는 [연기된 상태로 유지](#tools-that-stay-deferred-below-the-threshold)될 수 있습니다 |
| `auto:N` | 사용자 정의 백분율이 있는 임계값 모드. `N`은 0-100입니다. 예를 들어 5%의 경우 `auto:5` |
| `false` | 모든 MCP 도구가 미리 로드되고, 연기 없음 |

```bash theme={null}
# 사용자 정의 5% 임계값 사용
ENABLE_TOOL_SEARCH=auto:5 claude

# 도구 검색 완전히 비활성화
ENABLE_TOOL_SEARCH=false claude
```

또는 [settings.json `env` 필드](https://code.claude.com/docs/ko/settings-reference#env)에서 값을 설정하세요.

`ToolSearch` 도구를 특별히 비활성화할 수도 있습니다:

```json theme={null}
{
  "permissions": {
    "deny": ["ToolSearch"]
  }
}
```

`ToolSearch`를 거부하거나 [`--tools`](https://code.claude.com/docs/ko/cli-reference#cli-flags)에서 제외하면 MCP 도구가 대신 미리 로드되지만, 요청에는 여전히 자리 표시자 `defer_loading` 항목이 포함될 수 있습니다. 게이트웨이가 해당 항목을 거부하는 경우 [LLM 게이트웨이를 통한 도구 검색](#tool-search-through-a-gateway)을 참조하세요.

#### LLM 게이트웨이를 통한 도구 검색

> [!NOTE]
>
> 다음 경우는 다른 곳에서 다룹니다:
>
> * **`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`를 설정한 경우**: [도구 검색에 미치는 영향](#configure-tool-search)을 참조하세요
> * **`defer_loading` 또는 `tool_reference`가 언급된 오류로 요청이 실패한 경우**: [Extra inputs are not permitted](https://code.claude.com/docs/ko/errors.md#extra-inputs-are-not-permitted)를 참조하세요

`ANTHROPIC_BASE_URL`이 게이트웨이를 가리키는 경우, Claude Code는 게이트웨이가 `defer_loading` 도구 필드와 `tool_reference` 블록을 [`anthropic-beta` 헤더와 함께](https://code.claude.com/docs/ko/llm-gateway-protocol#beta-header-and-body-field-pairs) 전달할 것으로 예상합니다. 게이트웨이 뒤에서도 도구 검색은 기본적으로 켜져 있으므로, MCP 도구는 [연기](#scale-with-mcp-tool-search)되고 요청에는 해당 필드와 블록이 포함됩니다. v2.1.304 이전에는 `ENABLE_TOOL_SEARCH`가 `true`, `auto` 또는 `auto:N`이 아닌 한 게이트웨이 뒤에서 도구 검색이 꺼져 있었습니다.

v2.1.305 이상에서는 Claude Code가 `400` 또는 `422` 이후에 [도구 검색 없이 요청을 재시도](https://code.claude.com/docs/ko/llm-gateway-protocol.md#retry-without-tool-search)할 수 있습니다. 재시도가 성공하면 화면에 아무것도 표시되지 않으며 별도로 조치할 필요가 없습니다. MCP 도구가 대신 미리 로드됩니다. Claude Code는 나중에 도구 검색을 다시 시도하며, 이때 거부되는 요청이 한 번 더 발생합니다.

#### `ENABLE_TOOL_SEARCH=auto` 임계값 미만에서도 연기된 상태로 유지되는 도구

도구 정의의 합계가 `auto` 임계값 미만인데도 [`/context`](https://code.claude.com/docs/ko/commands#all-commands)가 도구를 `(deferred)` 또는 `(loaded on-demand)`로 표시한다면, 이 대화에서 도구 검색이 이미 켜졌고 켜진 상태로 유지된 것입니다. 합계는 나중에 줄어들 수 있으며, 예를 들어 세션을 재개한 후 MCP 서버가 다시 연결되는 동안 줄어들 수 있습니다. 별도로 조치할 필요는 없습니다. Claude는 작업에 필요할 때 해당 도구를 각각 로드합니다.

### 서버를 연기에서 제외

서버의 도구가 항상 검색 단계 없이 Claude에게 표시되어야 하는 경우, 해당 서버의 구성에서 `alwaysLoad`를 `true`로 설정하세요. 그러면 해당 서버의 도구가 `ENABLE_TOOL_SEARCH` 설정과 관계없이 컨텍스트에 로드됩니다. 각 미리 로드된 도구가 대화에 사용할 수 있는 컨텍스트를 소비하므로, Claude가 모든 턴에서 필요한 적은 수의 도구에 이를 사용하세요.

다음 `.mcp.json` 항목은 다른 서버는 연기된 상태로 두고 하나의 HTTP 서버를 제외합니다:

```json theme={null}
{
  "mcpServers": {
    "core-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

`alwaysLoad` 필드는 모든 서버 유형에서 사용 가능합니다.

`alwaysLoad: true`를 설정하면 시작 시 서버의 도구를 기다리게 되며, 첫 번째 프롬프트가 구축될 때 도구가 있어야 하므로 표준 5초 연결 타임아웃으로 제한됩니다. 유효한 [`cached` 항목](#server-status-detail)이 있는 원격 서버는 연결하지 않고 캐시에서 도구를 제공하므로 시작을 지연시키지 않습니다. 다른 서버는 기본적으로 백그라운드에서 연결됩니다. [`MCP_CONNECTION_NONBLOCKING=0`](https://code.claude.com/docs/ko/env-vars)을 설정하여 시작이 이들을 기다리도록 하세요.

### 서버의 도구 연기

서버의 모든 도구를 도구 검색 뒤에 유지하려면 MCP 구성의 해당 서버 항목에 `"alwaysLoad": false`를 설정하세요. 여기에는 서버 작성자가 [미리 로드하도록 표시한](#per-tool-alwaysload) 도구도 포함됩니다. `alwaysLoad`를 생략하면 표시된 도구는 미리 로드됩니다. Claude Code v2.1.287 이상이 필요합니다.

## MCP 프롬프트를 명령어로 사용하기

MCP 서버는 Claude Code에서 명령어로 사용 가능한 프롬프트를 노출할 수 있습니다.

`anthropic-skills`라는 이름의 서버에서 나온 프롬프트는 표시되지 않습니다. Claude Code는 claude.ai에서 동기화된 스킬을 위해 [해당 이름을 예약](https://code.claude.com/docs/ko/skills.md#names-reserved-for-synced-skills)하기 때문입니다. 서버의 도구는 여전히 작동합니다. MCP 구성에서 서버의 이름을 바꾸어 프롬프트를 나열합니다.

### MCP 프롬프트 실행하기

**1. 사용 가능한 프롬프트 발견하기**

`/`를 입력하여 MCP 서버의 프롬프트를 포함한 사용 가능한 명령어를 확인합니다. Claude Code는 각 MCP 프롬프트를 `/servername:promptname (MCP)` 형식으로 나열합니다. `/mcp__servername__promptname`을 입력하여 실행할 수도 있습니다.

**2. 인수 없이 프롬프트 실행하기**

```text wrap theme={null}
/mcp__github__list_prs
```

**3. 인수를 포함하여 프롬프트 실행하기**

많은 프롬프트는 인수를 허용합니다. 명령어 뒤에 공백으로 구분된 인수를 전달합니다. Claude Code는 공백을 기준으로 인수를 분할하므로 각 인수는 단일 토큰입니다:

```text wrap theme={null}
/mcp__github__pr_review 456
```

```text wrap theme={null}
/mcp__jira__create_issue login-bug high
```

> [!TIP]
>
> 팁:
>
> * MCP 프롬프트는 연결된 서버에서 동적으로 발견됩니다
> * 인수는 프롬프트의 정의된 매개변수를 기반으로 구문 분석됩니다
> * 프롬프트 결과는 대화에 직접 주입됩니다
> * `/mcp__servername__promptname` 형식에서 Claude Code는 서버 이름의 `A-Z`, `a-z`, `0-9`, `_`, `-` 범위 밖의 모든 문자를 `_`로 바꾸고 서버가 선언한 프롬프트 이름을 사용합니다

## 관리형 MCP 구성

조직에서 사용자가 연결할 수 있는 MCP 서버를 중앙에서 제어해야 하는 경우 [관리형 MCP 구성](https://code.claude.com/docs/ko/managed-mcp.md)을 참조하십시오. 이 문서에서는 `managed-mcp.json`으로 고정 서버 세트를 배포하고, `managedMcpServers`로 모든 사용자에게 서버를 제공하며, `allowedMcpServers` 및 `deniedMcpServers`로 서버를 제한하고, 서버가 차단되었을 때 사용자에게 표시되는 내용을 다룹니다.
