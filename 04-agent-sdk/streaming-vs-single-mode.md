> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 실행 중인 에이전트에 메시지 보내기

> 스트리밍 입력으로 하나의 Agent SDK 세션에 후속 메시지와 이미지를 보내고, 각 응답을 읽고, 응답을 중단하여 Claude의 방향을 바꿉니다.

스트리밍 입력은 Agent SDK 세션을 열린 상태로 유지하므로 애플리케이션이 세션이 실행되는 동안 두 개 이상의 메시지를 보낼 수 있습니다. 메시지에 이미지를 첨부하거나 응답을 도중에 멈추고 Claude의 방향을 바꿀 수도 있습니다.

> [!NOTE]
>
> 스트리밍 입력은 사용자가 보내는 메시지를 다룹니다. Claude의 응답이 생성되는 대로 표시하려면 [실시간으로 응답 스트리밍하기](https://code.claude.com/docs/ko/agent-sdk/streaming-output.md)를 참조하십시오.

## 단일 호출 또는 스트리밍 입력 선택하기

채팅 인터페이스처럼 Claude와 대화를 이어가는 애플리케이션에는 스트리밍 입력을 선택합니다. 메시지에 이미지를 첨부하거나, 응답을 중단하거나, 세션이 실행되는 동안 [모델 또는 권한 모드를 전환](https://code.claude.com/docs/ko/agent-sdk/configuration.md#change-configuration-mid-session)하려면 스트리밍 입력을 사용합니다.

단일 호출은 하나의 프롬프트 문자열을 `query()`에 전달합니다. 이 호출은 Claude가 응답한 후 종료됩니다. 단일 호출은 서버리스 함수와 같은 단일 작업에 적합합니다. 해당 호출이 종료된 후 후속 작업을 하려면 세션을 재개하는 새 호출을 시작합니다. 자세한 내용은 [계속, 재개 및 포크](https://code.claude.com/docs/ko/agent-sdk/sessions.md#continue-resume-and-fork)를 참조하십시오.

## 세션에 두 개 이상의 메시지 보내기

* **TypeScript**: [`SDKUserMessage`](https://code.claude.com/docs/ko/agent-sdk/typescript#sdkusermessage) 객체를 yield하는 [비동기 제너레이터](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function%2A)를 작성하고 이를 `query()`의 `prompt`로 전달합니다. 제너레이터가 yield 사이에 사용자의 다음 메시지를 기다리도록 합니다.
* **Python**: `ClaudeSDKClient`를 열고 각 메시지를 `client.query()`에 전달합니다. 텍스트 메시지는 문자열로 전달합니다. 이미지를 첨부하려면 사용자 메시지 dict를 yield하는 [비동기 제너레이터](https://docs.python.org/3/glossary.html#term-asynchronous-generator)를 전달합니다.

Claude가 각 메시지에 별도의 응답으로 답하게 하려면 다음 메시지를 보내기 전에 이전 응답의 [결과 메시지](#read-each-response)를 기다립니다:

* **TypeScript**: 제너레이터가 promise를 await하도록 합니다. 결과 메시지가 도착하면 `query()`에 대한 `for await` 루프에서 이를 resolve합니다.
* **Python**: [`receive_response()`](https://code.claude.com/docs/ko/agent-sdk/python#claudesdkclient) 루프가 끝난 후 다음 메시지로 `client.query()`를 호출합니다.

> [!NOTE]
>
> 도구 호출 중에 보낸 메시지는 해당 도구 호출이 끝난 후 Claude에 전달됩니다. 그러면 Claude는 그 메시지와 이전 메시지에 하나의 응답으로 답합니다. 턴이 먼저 끝나면 Claude는 그 메시지에 대해 새 턴을 시작합니다. 자세한 내용은 [턴과 예산](https://code.claude.com/docs/ko/agent-sdk/agent-loop.md#turns-and-budget)을 참조하십시오.

### 이미지와 함께 후속 메시지 보내기

이 예제는 텍스트 질문을 보낸 다음 이미지가 포함된 후속 메시지를 보내고, 각각에 대한 Claude의 응답을 출력합니다. 실행하기 전에 작업 디렉터리에 PNG 이미지를 `diagram.png`로 저장하십시오:

```typescript TypeScript theme={null}
import { readFile } from "node:fs/promises";
import { query, type SDKUserMessage } from "@anthropic-ai/claude-agent-sdk";

let firstResponseDone!: () => void;
const firstResponseFinished = new Promise<void>((resolve) => {
  firstResponseDone = resolve;
});

async function* messages(): AsyncGenerator<SDKUserMessage> {
  yield {
    type: "user",
    message: {
      role: "user",
      content: "Explain in two sentences what a message queue does.",
    },
    parent_tool_use_id: null,
  };

  await firstResponseFinished;

  const image = await readFile("diagram.png");
  yield {
    type: "user",
    message: {
      role: "user",
      content: [
        { type: "text", text: "Describe this image in one sentence." },
        {
          type: "image",
          source: {
            type: "base64",
            media_type: "image/png",
            data: image.toString("base64"),
          },
        },
      ],
    },
    parent_tool_use_id: null,
  };
}

let responses = 0;
for await (const message of query({ prompt: messages() })) {
  if (message.type === "assistant") {
    for (const block of message.message.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
  } else if (message.type === "result") {
    responses += 1;
    console.log(`Response ${responses} finished: ${message.subtype}`);
    if (responses === 1) {
      firstResponseDone();
    }
  }
}
```

```python Python theme={null}
import asyncio
import base64
from pathlib import Path

from claude_agent_sdk import AssistantMessage, ClaudeSDKClient, ResultMessage, TextBlock


async def image_message():
    image_data = base64.b64encode(Path("diagram.png").read_bytes()).decode()
    yield {
        "type": "user",
        "message": {
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe this image in one sentence."},
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/png",
                        "data": image_data,
                    },
                },
            ],
        },
    }


async def main():
    async with ClaudeSDKClient() as client:
        await client.query("Explain in two sentences what a message queue does.")
        async for message in client.receive_response():
            if isinstance(message, AssistantMessage):
                for block in message.content:
                    if isinstance(block, TextBlock):
                        print(block.text)
            elif isinstance(message, ResultMessage):
                print(f"Response 1 finished: {message.subtype}")

        await client.query(image_message())
        async for message in client.receive_response():
            if isinstance(message, AssistantMessage):
                for block in message.content:
                    if isinstance(block, TextBlock):
                        print(block.text)
            elif isinstance(message, ResultMessage):
                print(f"Response 2 finished: {message.subtype}")


asyncio.run(main())
```

어느 버전을 실행하든 예제는 `Response 1 finished: success`와 `Response 2 finished: success`를 출력합니다.

Claude가 이미지를 보지 못했다면 [Image could not be processed](https://code.claude.com/docs/ko/agent-sdk/troubleshooting.md#image-could-not-be-processed)를 참조하십시오.

### TypeScript에서 채팅 인터페이스의 메시지 전달하기

큐를 통해 사용자의 메시지를 프롬프트 제너레이터에 전달합니다:

* **`pushMessage()`**: 인터페이스의 입력 핸들러가 사용자가 보내는 각 메시지에 대해 이를 호출합니다.
* **`closeInput()`**: 사용자가 채팅을 닫으면 핸들러가 이를 호출합니다.
* **`userMessages()`**: `query()`의 `prompt`로 전달하는 제너레이터입니다.

`pushMessage()`는 각 메시지를 배열에 추가하고, 제너레이터는 그 배열에서 읽습니다. 배열이 비어 있으면 제너레이터는 메시지가 도착하거나 채팅이 닫힐 때까지 기다립니다:

```typescript theme={null}
import type { SDKUserMessage } from "@anthropic-ai/claude-agent-sdk";

const pending: string[] = [];
let wake: (() => void) | null = null;
let closed = false;

// The interface's input handler calls this with each message the user sends.
function pushMessage(text: string): void {
  pending.push(text);
  wake?.();
}

// The interface calls this when the user closes the chat.
function closeInput(): void {
  closed = true;
  wake?.();
}

async function* userMessages(): AsyncGenerator<SDKUserMessage> {
  while (true) {
    const text = pending.shift();
    if (text !== undefined) {
      yield { type: "user", message: { role: "user", content: text }, parent_tool_use_id: null };
    } else if (closed) {
      return;
    } else {
      await new Promise<void>((resolve) => (wake = resolve));
      wake = null;
    }
  }
}
```

응답 중에 push한 메시지들은 하나의 응답을 공유할 수 있습니다. 응답 중에 push한 메시지를 Claude가 언제 읽을지 선택하려면 메시지의 [`priority`](https://code.claude.com/docs/ko/agent-sdk/typescript#sdkusermessage) 필드를 설정합니다.

## 각 응답 읽기

Claude는 각 응답을 결과 메시지로 끝냅니다.

* **TypeScript**: `query()`에 대한 `for await` 루프는 각 응답의 메시지를 순서대로 yield합니다. 루프는 제너레이터가 return한 후 마지막 응답의 결과 메시지 다음에 끝납니다. 결과를 그것이 답하는 메시지와 연결하려면 보내는 각 메시지에 `uuid`를 설정하고 결과의 [`user_message_uuids`](https://code.claude.com/docs/ko/agent-sdk/typescript#user_message_uuids)를 읽습니다.
* **Python**: 각 루프는 다음 [`ResultMessage`](https://code.claude.com/docs/ko/agent-sdk/python#resultmessage) 이후에 멈추므로 응답마다 `receive_response()` 루프를 시작합니다. 클라이언트는 메시지 간에 대화의 컨텍스트를 유지합니다. 자세한 내용은 [자동 세션 관리](https://code.claude.com/docs/ko/agent-sdk/sessions.md#automatic-session-management)를 참조하십시오.

결과 메시지의 `subtype` 필드는 `success` 또는 `error_during_execution`과 같이 응답이 어떻게 끝났는지 보고합니다.

마지막 응답이 오류 결과로 끝나는 경우:

* **TypeScript**: `query()`에 대한 루프는 해당 결과를 yield한 다음 throw합니다. 예외를 처리하려면 루프를 `try`/`catch`로 감싸십시오. throw 이후에도 대화를 이어가려면 [세션을 재개](https://code.claude.com/docs/ko/agent-sdk/sessions.md#continue-resume-and-fork)하는 새 `query()` 호출을 시작합니다. 제너레이터에 아직 보낼 메시지가 남아 있는 동안에는 이전 응답의 오류 결과가 throw하지 않습니다.
* **Python**: `ClaudeSDKClient`의 `receive_response()`는 raise하지 않고 오류 결과를 yield합니다.

각 결과 하위 유형의 의미는 [결과 처리](https://code.claude.com/docs/ko/agent-sdk/agent-loop.md#handle-the-result)를 참조하십시오.

## Claude의 응답 중단하기

응답을 도중에 멈추고 세션은 열어 두려면 세션을 실행하는 객체에서 `interrupt()`를 호출합니다:

* **TypeScript**: 비동기 제너레이터를 `prompt`로 전달하고, `query()`가 반환하는 [`Query` 객체](https://code.claude.com/docs/ko/agent-sdk/typescript#query-object)를 저장한 다음 그 객체에서 `interrupt()`를 호출합니다.
* **Python**: `ClaudeSDKClient`에서 `interrupt()`를 호출합니다. `receive_response()` 루프가 응답을 읽고 있다면 그 루프는 중단된 응답의 `ResultMessage`에서 끝납니다. 해당 결과가 도착한 후 다음 메시지를 보내십시오.

응답 중에 `interrupt()`를 호출하면 해당 응답은 `error_during_execution` 결과로 끝납니다. 중단 전에 보냈지만 Claude가 아직 읽지 않은 메시지는 중단된 응답이 끝난 후에도 여전히 Claude에 전달됩니다. 마지막 응답이 오류 결과일 때 TypeScript 루프가 어떻게 동작하는지는 [각 응답 읽기](#read-each-response)를 참조하십시오.

이 예제는 Claude에게 긴 에세이를 요청합니다. 예제는 세션이 시작되고 3초 후에 `interrupt()`를 호출한 다음, 중단된 응답이 끝나면 같은 세션에 두 번째 메시지를 보냅니다:

```typescript TypeScript theme={null}
import { query, type SDKUserMessage } from "@anthropic-ai/claude-agent-sdk";

let firstResponseDone!: () => void;
const firstResponseFinished = new Promise<void>((resolve) => {
  firstResponseDone = resolve;
});

async function* messages(): AsyncGenerator<SDKUserMessage> {
  yield {
    type: "user",
    message: {
      role: "user",
      content: "Write a 2,000-word essay on the history of the printing press.",
    },
    parent_tool_use_id: null,
  };

  await firstResponseFinished;

  yield {
    type: "user",
    message: {
      role: "user",
      content: "In one sentence, what is a prime number?",
    },
    parent_tool_use_id: null,
  };
}

const conversation = query({ prompt: messages() });

let responses = 0;
for await (const message of conversation) {
  if (message.type === "system" && message.subtype === "init" && responses === 0) {
    setTimeout(async () => {
      await conversation.interrupt();
      console.log("Interrupt sent");
    }, 3000);
  } else if (message.type === "assistant") {
    for (const block of message.message.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
  } else if (message.type === "result") {
    responses += 1;
    console.log(`Response ${responses} finished: ${message.subtype}`);
    if (responses === 1) {
      firstResponseDone();
    }
  }
}
```

```python Python theme={null}
import asyncio

from claude_agent_sdk import AssistantMessage, ClaudeSDKClient, ResultMessage, TextBlock


async def main():
    async with ClaudeSDKClient() as client:
        await client.query("Write a 2,000-word essay on the history of the printing press.")
        await asyncio.sleep(3)
        await client.interrupt()
        print("Interrupt sent")
        async for message in client.receive_response():
            if isinstance(message, AssistantMessage):
                for block in message.content:
                    if isinstance(block, TextBlock):
                        print(block.text)
            elif isinstance(message, ResultMessage):
                print(f"Response 1 finished: {message.subtype}")

        await client.query("In one sentence, what is a prime number?")
        async for message in client.receive_response():
            if isinstance(message, AssistantMessage):
                for block in message.content:
                    if isinstance(block, TextBlock):
                        print(block.text)
            elif isinstance(message, ResultMessage):
                print(f"Response 2 finished: {message.subtype}")


asyncio.run(main())
```

어느 버전을 실행하든 첫 번째 응답은 에세이 도중에 멈추고 예제는 `Response 1 finished: error_during_execution`을 출력합니다. 그런 다음 Claude는 두 번째 메시지에 답합니다. 출력은 `Response 2 finished: success`로 끝납니다.

## 다음 단계

* [실시간으로 응답 스트리밍하기](https://code.claude.com/docs/ko/agent-sdk/streaming-output.md): Claude가 생성하는 대로 텍스트와 도구 호출을 표시합니다
* [승인 및 사용자 입력 처리하기](https://code.claude.com/docs/ko/agent-sdk/user-input.md): Claude의 권한 요청과 확인 질문에 답합니다
* [세션 중 구성 변경하기](https://code.claude.com/docs/ko/agent-sdk/configuration.md#change-configuration-mid-session): 세션이 실행되는 동안 모델 또는 권한 모드를 전환합니다
* TypeScript의 [`Query` 객체](https://code.claude.com/docs/ko/agent-sdk/typescript#query-object)와 Python의 [`ClaudeSDKClient`](https://code.claude.com/docs/ko/agent-sdk/python#claudesdkclient): 실행 중인 세션에 메시지를 보내거나 세션을 제어하는 메서드입니다
* [세션 작업하기](https://code.claude.com/docs/ko/agent-sdk/sessions.md): 대화를 재개, 계속 또는 포크합니다
