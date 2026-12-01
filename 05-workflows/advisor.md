> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 어려운 결정을 조언자 도구로 에스컬레이션하기

> 주 모델을 더 강력한 조언자 모델과 쌍으로 만들어 Claude가 작업 중 핵심 순간에 조언자를 참고하도록 합니다.

> [!NOTE]
>
> 조언자 도구는 실험적이며 Anthropic API, [Claude Platform on AWS](https://code.claude.com/docs/ko/claude-platform-on-aws.md) 또는 [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ko/claude-models-on-google-cloud-anthropic-managed.md)가 필요합니다. Claude Platform on AWS 또는 Claude Models on Google Cloud (Anthropic managed)에서는 Claude Code v2.1.300 이상이 필요합니다. Amazon Bedrock, Google Cloud의 Agent Platform 또는 Microsoft Foundry에서는 사용할 수 없습니다. 동작, 가격 책정 및 가용성은 변경될 수 있습니다.

조언자 도구를 사용하면 Claude가 작업 중 핵심 순간(예: 접근 방식을 확정하기 전, 반복되는 오류에 막혔을 때, 작업 완료를 선언하기 전)에 일반적으로 더 강력한 두 번째 모델을 참고할 수 있습니다. 조언자는 모든 도구 호출 및 결과를 포함한 전체 대화를 받고 Claude가 계속하기 전에 적용할 지침을 반환합니다.

조언자는 Anthropic의 인프라에서 서버 측으로 실행되며 [서버 도구](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)로 구독 및 API 청구 계정 모두에서 사용할 수 있습니다. 조언자로 작동할 모델을 선택하고 Claude가 호출 시기를 결정합니다.

이 페이지에서는 조언자를 활성화하는 방법, 허용되는 모델 쌍, Claude가 상담 중에 표시하는 내용, 조언자 사용이 청구되는 방식을 다룹니다.

## 조언자를 사용할 때

조언자는 대부분의 턴이 일상적이지만 계획 품질이 결과를 결정하는 길고 다단계 작업에 적합합니다. 예시로는 대규모 리팩토링, 오류가 계속 반복되는 디버깅 세션, Claude가 완료를 선언하기 전에 독립적으로 확인하고 싶은 작업이 있습니다.

계획할 것이 거의 없는 짧은 작업이나 모든 턴에 가장 강력한 모델이 필요한 작업에서는 가치가 적습니다. 이러한 경우 [주 모델을 전환](https://code.claude.com/docs/ko/model-config.md#setting-your-model)하거나 [조언자와 opusplan 및 서브에이전트 비교](#compare-with-related-features)를 참고하여 두 번째 의견을 얻는 다른 방법을 확인하세요.

## 조언자 활성화

조언자 모델을 세 가지 방법으로 설정할 수 있습니다:

* **`/advisor` 명령**: 세션 중간에 조언자를 설정 또는 변경하고 기본값으로 저장
* **`advisorModel` 설정**: [설정 파일](https://code.claude.com/docs/ko/settings.md)에서 지속적인 기본값 구성
* **`--advisor` 플래그**: 시작 시 단일 세션에 대해 조언자 설정

이 중 하나가 조언자를 활성화하면 주 모델이 [이를 지원](#choose-an-advisor-model)하는 세션에 대해 조언자가 활성화됩니다. 세션이 시작된 후 Claude Code는 `Advisor Tool (experimental) is on and may use more tokens · /advisor` 알림을 표시합니다. 사용을 중지하려면 [조언자 끄기](#turn-the-advisor-off)를 참고하세요.

일부 플랜에서 Fable을 조언자로 사용하려면 [Fable 사용량을 사용량 크레딧으로 청구하는 것에 대한 동의](https://code.claude.com/docs/ko/model-config.md#fable-and-usage-credits)도 필요합니다. 동의를 제공하기 전에 발생하는 상황에 대해서는 [Fable 조언자 및 사용량 크레딧](#fable-advisor-and-usage-credits)을 참고하세요.

### `/advisor` 명령 사용

인수 없이 `/advisor`를 실행하여 사용 가능한 조언자 모델을 나열하는 선택기를 열거나 모델을 직접 전달하세요:

```
/advisor opus
```

명령은 `Advisor set to`로 확인한 후 조언자 모델 이름을 표시합니다. 선택 항목은 사용자 설정의 `advisorModel`에 저장되고 세션 전체에서 유지됩니다. 단, [`advisorModel` 항목](https://code.claude.com/docs/ko/settings-reference#advisormodel)이 현재 세션에만 적용되는 경우는 제외됩니다.

이 명령은 터미널 선택기가 없는 곳에서도 작동합니다: [비대화형 모드](https://code.claude.com/docs/ko/headless.md)에서 `-p`를 사용할 때, Agent SDK에서, 데스크톱 앱에서, 그리고 [Remote Control](https://code.claude.com/docs/ko/remote-control.md)을 통해서입니다. 이는 Claude Code v2.1.260 이상이 필요합니다. 이러한 사용 환경에서:

* 인수 없이 `/advisor`를 실행하여 현재 조언자 모델과 이를 허용하는 별칭을 출력합니다.
* `/advisor opus`와 같이 모델을 사용하여 `/advisor`를 실행하여 설정합니다.
* `/advisor off`를 실행하여 끕니다.

Claude Code는 설정의 [`availableModels`](https://code.claude.com/docs/ko/model-config#restrict-model-selection) 허용 목록이 제외하는 저장된 조언자를 호출하지 않습니다. 조언자를 사용하려면 `/advisor`로 허용된 모델을 선택하세요.

Claude Code는 현재 주 모델이 지원하지 않는 조언자를 여전히 저장합니다. 해당 조언자는 [`/model`](https://code.claude.com/docs/ko/model-config#setting-your-model)을 사용하여 [호환되는 주 모델](#choose-an-advisor-model)로 전환한 후 활성화됩니다. API가 현재 대화에서 이미 저장된 조언자를 거부한 경우, 모델을 전환한 후에도 `/clear` 또는 `/compact`를 실행할 때까지 꺼진 상태로 유지됩니다.

### 설정에서 `advisorModel` 설정

세션을 열지 않고 조언자를 기본값으로 구성하려면 설정 파일에서 설정하세요:

```json theme={null}
{
  "advisorModel": "opus"
}
```

### `--advisor` 플래그 사용

저장된 설정을 변경하지 않고 단일 세션에 대해 조언자를 설정하려면 플래그를 사용하여 시작하세요:

```bash theme={null}
claude --advisor opus
```

Claude Code는 해당 세션에 대해 `advisorModel` 설정 대신 플래그를 사용합니다. `claude --help`에 `--advisor`를 나열하지 않습니다. Claude Code는 다음의 경우 시작 시 오류로 종료됩니다:

* 세션의 주 모델이 조언자를 지원하지 않음
* Haiku 4.5와 같은 요청된 모델이 조언자로 작동할 수 없음
* [`availableModels`](https://code.claude.com/docs/ko/model-config#restrict-model-selection) 허용 목록이 요청된 모델을 제외함
* Fable을 요청했고 계정이 여전히 [사용량 크레딧 동의](#fable-advisor-and-usage-credits)를 필요로 함

[백그라운드 세션](https://code.claude.com/docs/ko/agent-view.md)을 `--advisor`로 시작하고 이 중 하나가 적용되면 Claude Code는 종료하는 대신 조언자 없이 세션을 시작합니다.

전달한 모델이 조언자로 작동할 수 있지만 [주 모델보다 순위가 낮은](#choose-an-advisor-model) 경우, 백그라운드 세션 여부와 관계없이 세션이 시작됩니다. 이 경우 주 모델은 조언자 없이 실행됩니다.

## 조언자 모델 선택

Claude Code는 조언자 역할에 대한 기능을 기준으로 모델의 순위를 매기며, 조언자는 세션의 주 모델과 같거나 더 높은 순위여야 합니다. 각 행은 순위가 가장 낮은 주 모델부터 가장 높은 주 모델 순으로 나열됩니다:

| 주 모델 | 허용되는 조언자 |
| - | - |
| Haiku 4.5 | Fable, Opus, Sonnet, Haiku 5.5 |
| Sonnet 4.6 | Fable, Opus, Sonnet, Haiku 5.5 |
| Opus 4.6 | Fable, Opus, Sonnet 5 이상, Haiku 5.5 |
| Sonnet 5 또는 Haiku 5.5 | Fable, Opus 4.7 이상, Sonnet 5 이상, Haiku 5.5 |
| Opus 4.7 또는 Opus 4.8 | Fable, Opus 4.7 이상, Sonnet 5.5 |
| Sonnet 5.5 | Fable, Opus 5 이상, Sonnet 5.5 |
| Opus 5 또는 Opus 5.5 | Fable, Opus 5 이상 |
| Fable 5 | Fable 5.2, Fable 5.1 또는 Fable 5 |
| Fable 5.1 | Fable 5.2 또는 Fable 5.1 |
| Fable 5.2 | Fable 5.2 |

Fable 5.2는 Claude Code v2.1.321 이상이 필요하며, Fable 5.1은 v2.1.257 이상이 필요합니다. Fable 모델은 [Fable 액세스](https://code.claude.com/docs/ko/model-config.md#work-with-fable)가 필요합니다. Opus 4.7 또는 Opus 4.8 주 모델의 조언자로 Sonnet 5.5를 사용하려면 Claude Code v2.1.287 이상이 필요합니다. Haiku 5.5를 주 모델 또는 조언자로 사용하려면 Claude Code v2.1.293 이상이 필요합니다.

조언자를 `fable`, `opus`, 또는 `sonnet`으로 설정하세요. 이러한 별칭은 각 모델 제품군에 대한 Claude Code의 [기본 제공 기본 버전](https://code.claude.com/docs/ko/model-config.md#model-aliases)으로 확인되며, 새로운 Claude Code 릴리스와 함께 업데이트됩니다. `claude-opus-5-5` 또는 `claude-haiku-5-5`와 같은 전체 모델 ID를 전달할 수도 있습니다. Haiku 4.5는 조언자를 호출할 수 있지만 조언자로 작동할 수는 없습니다.

하위 에이전트는 구성된 조언자를 상속하고 자신의 모델에 대해 동일한 쌍 확인을 적용합니다.

Claude Code는 요청을 보내기 전에 쌍을 검증하며, API는 다시 한 번 검증합니다:

* 주 모델보다 순위가 낮은 조언자의 경우, Claude Code는 이를 주 모델의 요청에 첨부하지 않습니다. `/advisor` 명령 출력과 알림에 이것이 표시됩니다. [조언자가 현재 주 모델보다 성능이 낮음](https://code.claude.com/docs/ko/errors.md#advisor-is-less-capable-than-the-current-main-model)을 참조하세요. 자신의 모델이 쌍 확인을 만족하는 서브에이전트는 여전히 조언자를 사용할 수 있습니다.
* Claude Code가 첨부한 조언자의 쌍을 API가 거부하면, Claude Code는 조언자 없이 해당 요청을 다시 보냅니다. 대화는 조언자 없이 계속되므로 오류가 표시되지 않으며 조언자 호출도 발생하지 않습니다. 이후 `/advisor`로 다른 조언자를 선택하면 `/clear` 또는 `/compact` 후 및 새 세션에서 적용됩니다.
* 주 모델 또는 조언자가 Claude Code가 인식하지 못하는 모델이면 조언자가 첨부되지 않습니다.

### Fable 조언자 및 사용 크레딧

일부 플랜에서는 Fable 사용이 사용량 크레딧으로 청구되며, Fable을 조언자로 사용하는 경우도 동일하게 청구됩니다. 계정에 [Fable 사용을 사용량 크레딧으로 청구하기 위한 동의](https://code.claude.com/docs/ko/model-config.md#fable-and-usage-credits)가 필요한 경우, Fable을 조언자로 사용하기 전에 동의를 수락하세요.

동의를 수락하기 전에 Claude Code는 `/advisor fable`을 입력하거나 `/advisor` 선택기에서 Fable을 선택할 때 Fable을 조언자로 저장하지 않습니다. 대신 `/model fable`로 안내합니다. `claude --advisor fable`을 사용하면 Claude Code는 `/model fable`을 가리키는 메시지와 함께 시작 시 종료됩니다. [백그라운드 세션](#use-the-advisor-flag)에서는 종료하는 대신 조언자 없이 세션을 시작합니다. Fable이 이미 `advisorModel`로 저장된 경우 Claude Code는 조언자 없이 요청을 보냅니다. 주 모델이 조언자를 지원하는 대화형 세션에서는 `/model fable`을 가리키는 알림도 표시됩니다.

동의를 수락하려면 `/model fable`을 실행하고 Fable을 계속 사용하도록 선택하세요. Claude Code는 동의를 기록하고 [Fable을 선택한 모델로 저장](https://code.claude.com/docs/ko/model-config.md#default-model-setting)합니다. 그런 다음 Fable을 조언자로 선택하세요.

### 일반적인 모델 쌍

허용되는 모든 쌍이 작동합니다. 이러한 조합은 비용과 기능을 다양한 방식으로 균형을 맞춥니다:

| 쌍 | 사용 시기 |
| - | - |
| Sonnet 주 + Opus 조언자 | Sonnet은 일상적인 작업을 처리하고 계획, 모호한 실패, 완료 확인을 Opus로 에스컬레이션합니다 |
| Sonnet 주 + Fable 조언자 | 전체 Fable을 실행하지 않고 결정 지점에서 Fable 지침을 받습니다. Fable 액세스가 필요합니다 |
| Haiku 주 + Opus 조언자 | 강력한 계획을 갖춘 가장 저렴한 주 모델입니다. Haiku 단독보다 비용이 높지만 주 모델을 Sonnet 또는 Opus로 전환하는 것보다 낮을 것으로 예상됩니다 |
| Opus 주 + Opus 조언자 | 두 번째 Opus가 첫 번째를 검토합니다. 비용보다 독립적인 확인이 더 중요한 높은 위험도 작업에 유용합니다 |
| Fable 주 + Fable 조언자 | Fable을 사용할 수 있을 때 가장 높은 기능 쌍입니다. Claude Code는 Fable 주 모델에 Opus 또는 Sonnet 조언자를 적용하지 않습니다 |
| Sonnet 주 + Sonnet 조언자 | 일상적인 간과를 포착하기 위한 저비용 두 번째 의견 |

## Claude가 조언자를 참고할 때

Claude는 조언자를 호출할 시기를 결정합니다. 접근 방식을 확정하기 전, 오류가 계속 반복될 때, 작업 완료를 선언하기 전에 참고하는 경향이 있지만 타이밍은 규칙 기반이 아닌 모델 기반입니다.

프롬프트에서 `consult the advisor before you continue`와 같이 다른 도구를 요청하는 것과 같은 방식으로 상담을 요청할 수 있습니다. 조언자 호출을 제한하거나 강제하는 설정은 없습니다. 작업 중에 Claude가 더 자주 또는 덜 자주 참고하기를 원하면 지침에서 말하세요.

## 세션 중에 표시되는 내용

Claude가 조언자를 호출하면 대화 기록에 호출이 진행 중인 동안 조언자 모델 이름이 있는 `Advising` 줄이 표시됩니다. 결과가 반환되면 줄은 조언자가 지침을 제공했는지 여부를 보고합니다:

* **Reviewed**: 줄은 조언자가 대화를 검토했음을 확인합니다. 조언자가 읽을 수 있는 지침을 반환한 경우 `Ctrl+O`를 눌러 읽으세요.
* **Declined**: 줄은 `Advisor declined to advise on this request`로 표시됩니다. 조언자가 이유를 제공한 경우 `Ctrl+O`를 눌러 읽으세요.
* **Unavailable**: 조언자 호출이 실패했으며 줄은 `Advisor unavailable (<error_code>)`로 표시됩니다. 여기서 `<error_code>`는 호출이 반환한 코드입니다.

Claude는 일반적으로 조언자의 지침을 따르지만 자신의 증거가 특정 주장과 모순될 때 적응합니다. 권장 단계가 시도했을 때 실패하거나 파일 내용이 조언과 모순되면 Claude는 지침을 무조건 따르기보다는 충돌을 표시합니다.

조언자는 항상 전체 대화를 받고 Claude가 타이밍을 제어합니다. 더 많은 제어 또는 다른 구성을 원하면 [조언자와 서브에이전트 및 opusplan 비교](#compare-with-related-features)를 참고하세요.

## 비용

Claude가 조언자를 호출할 때 조언자 모델이 대화를 읽으므로 각 호출은 주 모델의 사용 외에도 조언자 모델의 요금으로 토큰을 소비합니다. 이러한 조언자 토큰이 청구되는 방식은 결제 방식에 따라 달라집니다:

* **API 청구**: 조언자 토큰에 대해 조언자 모델의 입력 및 출력 요금을 지불합니다
* **구독 계획**: 조언자 사용은 계획의 사용 한도에 포함되며, Fable 조언자가 Fable 사용이 하는 계획에서 [사용 크레딧](https://code.claude.com/docs/ko/model-config.md#fable-and-usage-credits)으로 청구되는 경우는 예외입니다

Fable 조언자가 사용량 크레딧과 함께 작동하는 방식은 [Fable 조언자 및 사용량 크레딧](#fable-advisor-and-usage-credits)을 참고하세요.

Claude는 모든 턴이 아닌 결정 지점에서 조언자를 호출하므로 더 빠른 주 모델을 더 강력한 조언자와 쌍으로 만드는 것이 일반적으로 전체 강력한 모델을 실행하는 것보다 비용이 적습니다. 조언자 사용은 [`/usage`](https://code.claude.com/docs/ko/costs#track-your-costs)에 표시된 세션 합계에 포함됩니다.

조언자 토큰이 API 응답에서 보고되는 방식에 대해서는 Claude API 설명서의 [사용량 및 청구](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#usage-and-billing)를 참고하세요.

## 프롬프트 캐싱에 미치는 영향

세션 중간에 조언자를 활성화하거나 비활성화해도 주 모델의 [프롬프트 캐시](https://code.claude.com/docs/ko/prompt-caching.md)가 무효화되지 않습니다. [모델 전환](https://code.claude.com/docs/ko/prompt-caching.md#switching-models)과 달리 `/advisor` 토글은 캐시된 접두사를 유지하고 조언자가 반환한 지침은 나중의 턴에서 대화 기록의 일부로 캐시됩니다.

조언자 모델 자체의 대화 읽기는 캐시되지 않습니다. 각 조언자 호출은 전체 대화를 새로 처리하며 호출 간에 재사용이 없습니다.

## 요구 사항

* **제공자**: Anthropic API, [Claude Platform on AWS](https://code.claude.com/docs/ko/claude-platform-on-aws.md) 또는 [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ko/claude-models-on-google-cloud-anthropic-managed.md)이며, Amazon Bedrock, Google Cloud의 Agent Platform 또는 Microsoft Foundry는 해당되지 않습니다. Claude Platform on AWS 또는 Claude Models on Google Cloud (Anthropic managed)에서 조언자를 사용하려면 Claude Code v2.1.300 이상이 필요합니다.
* **LLM 게이트웨이**: `ANTHROPIC_BASE_URL`로 구성된 [LLM 게이트웨이](https://code.claude.com/docs/ko/llm-gateway)를 통하는 경우, 가용성은 게이트웨이가 요청을 Anthropic API로 그대로 전달하는지 여부에 따라 달라집니다. 게이트웨이 또는 그 업스트림이 조언자 도구를 인식하지 못하는 경우 Claude Code가 응답하는 방식에 대해 [자동 재시도 및 오류 전달](https://code.claude.com/docs/ko/llm-gateway-protocol.md#automatic-retry-and-error-forwarding)을 참조하십시오.
* **지원되는 주 모델**: Fable, Opus 4.6 이상, Sonnet 4.6 이상, Haiku 4.5 또는 Haiku 5.5. 각 모델이 어떤 조언자를 허용하는지는 [조언자 모델 선택](#choose-an-advisor-model)을 참조하십시오.
* **기능 플래그 가져오기**: Claude Platform on AWS 또는 Claude Models on Google Cloud (Anthropic managed)를 사용하는 경우를 제외하고, 조언자에는 Anthropic에서 가져온 기능 플래그가 필요합니다. `DISABLE_TELEMETRY`와 같이 가져오기를 끄는 변수가 설정된 세션에는 해당 플래그가 없습니다. 세션을 확인하려면 [가져오기를 건너뛰거나 플래그 없이 시작하는 세션](https://code.claude.com/docs/ko/env-vars.md#features-that-need-feature-flag-fetching)을 참조하십시오.

## 조언자 끄기

조언자 사용을 중지하려면 `/advisor off`를 실행하거나 `/advisor` 선택기에서 **No advisor**를 선택하세요:

```
/advisor off
```

조언자 도구를 완전히 비활성화하려면 `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`을 설정하세요. `/advisor` 명령을 사용할 수 없게 되며 구성된 `advisorModel`은 무시됩니다. `--advisor` 플래그는 허용되지만 효과가 없습니다. [환경 변수](https://code.claude.com/docs/ko/env-vars.md)를 참고하세요.

## 관련 기능과 비교

조언자는 모델 강점을 결합하는 여러 방법 중 하나입니다. 더 강력한 모델을 언제 포함할지에 따라 선택하세요.

| 접근 방식 | 더 강력한 모델이 실행되는 시기 | 시작 방식 |
| - | - | - |
| 조언자 도구 | 작업 중간의 결정 지점에서 | Claude가 지침이 필요할 때 호출합니다 |
| [`opusplan`](https://code.claude.com/docs/ko/model-config#opusplan-model-setting) | [계획 모드 중 `availableModels`에서 허용될 때](https://code.claude.com/docs/ko/model-config#restrict-model-selection), 그 다음 실행을 위해 Sonnet으로 전환 | 계획 모드를 입력합니다 |
| [서브에이전트](https://code.claude.com/docs/ko/sub-agents.md#choose-a-model) (`model` 설정) | 전체 위임된 부작업에 대해 | Claude가 위임하거나 서브에이전트를 호출합니다 |
| [`/model`](https://code.claude.com/docs/ko/model-config#setting-your-model) | 이후의 모든 턴에 대해 | 모델을 전환합니다 |

## 참고 항목

* [모델 구성](https://code.claude.com/docs/ko/model-config.md): 모델 전환, 노력 수준 설정, `opusplan` 사용
* [비용 효과적으로 관리](https://code.claude.com/docs/ko/costs.md): 모델 전체의 토큰 사용량 추적
* [Claude API의 조언자 도구](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool): 기본 서버 도구 이해 또는 Messages API에서 직접 사용
* [조언자 전략](https://claude.com/blog/the-advisor-strategy): 빠른 주 모델을 더 강력한 조언자와 쌍으로 만드는 이유
