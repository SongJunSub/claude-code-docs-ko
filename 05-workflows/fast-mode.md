> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 빠른 모드로 응답 속도 향상

> Claude Code에서 `/fast`로 빠른 모드를 전환하여 더 빠른 Opus 및 Fable 응답을 받습니다.

> [!NOTE]
>
> Claude Fable 5.2 및 Claude Opus 5.5의 빠른 모드를 사용할 수 있으며, Claude Opus 5 및 Claude Opus 4.8의 빠른 모드는 [리서치 프리뷰](#research-preview) 단계입니다.

빠른 모드는 지원되는 모델을 위한 고속 구성으로, 토큰당 더 높은 비용으로 모델을 최대 2.5배 빠르게 만듭니다. 빠른 반복이나 라이브 디버깅과 같은 대화형 작업에서 속도가 필요할 때 `/fast`로 켜고, 비용이 지연 시간보다 중요할 때 끕니다.

빠른 모드는 비용 효율성보다 속도를 우선시하는 다른 API 구성으로 동일한 모델을 사용하므로, 품질과 기능은 동일하게 유지됩니다. Anthropic API에서 빠른 모드는 Fable 5.2, Opus 5.5, Opus 5 및 Opus 4.8에서 지원되며, Sonnet, Haiku 또는 다른 모델에서는 지원되지 않습니다. Google Cloud의 Agent Platform에서 제공되는 모델에 대해서는 [Agent Platform에서 빠른 모드 사용](#use-fast-mode-on-agent-platform)을 참조하십시오.

> [!WARNING]
>
> Opus 4.8의 빠른 모드는 2026년 10월 30일에 deprecated되었으며 2026년 11월 30일에 제거될 예정입니다. 이 날짜 이후에도 빠른 모드가 켜진 상태로 Opus 4.8을 모델로 사용하고 있다면 API가 요청을 거부합니다. 해당 날짜까지 Opus 5.5로 전환하거나 세션에서 빠른 모드를 끄십시오.
>
> * **빠른 모드를 계속 사용하려면**: [`/model`](https://code.claude.com/docs/ko/model-config#setting-your-model)을 사용하여 [Opus 5.5](https://code.claude.com/docs/ko/model-config.md#model-aliases)로 전환합니다. 이를 위해서는 Claude Code v2.1.280 이상이 필요합니다. 전환 후에도 빠른 모드는 켜진 상태로 유지됩니다. 새 세션이 여전히 Opus 4.8로 시작된다면 [새 세션이 선택한 모델과 다른 모델로 시작되는 경우](https://code.claude.com/docs/ko/model-config.md#a-new-session-starts-on-a-different-model-than-you-picked)를 참조하십시오.
> * **표준 속도로 Opus 4.8을 계속 사용하려면**: [`/fast off`](https://code.claude.com/docs/ko/commands)를 실행합니다.

Opus 4.7은 빠른 모드를 지원하지 않으므로, 이로 전환하면 빠른 모드가 꺼집니다. Opus 4.7의 빠른 모드는 2026년 6월 25일에 더 이상 사용되지 않으며 2026년 7월 24일에 제거되었습니다.

알아야 할 사항:

* Claude Code CLI에서 `/fast`를 사용하여 빠른 모드를 전환합니다. [VS Code 확장 프로그램](https://code.claude.com/docs/ko/vs-code.md)은 선택한 모델이 빠른 모드를 지원할 때 **빠른 모드 전환** 명령을 제공합니다. Anthropic API에서는 Claude Code가 해당 전환을 [`fastMode` 설정](#toggle-fast-mode)에 저장합니다.
* Anthropic의 빠른 모드 가격은 MTok 입력/출력당 Fable 5.2에서 \$16/\$80, Opus 5.5에서 \$8/\$40, Opus 5 및 Opus 4.8에서 \$10/\$50입니다.
* 구독 요금제(Pro/Max/Ultra/Team/Enterprise)의 Claude Code 사용자, Claude Console, 그리고 [조건부로](#use-fast-mode-on-agent-platform) Google Cloud의 Agent Platform에서 사용할 수 있습니다. Team 및 Enterprise 조직은 먼저 소유자가 활성화해야 하며, Console 조직은 Opus 5 또는 Opus 4.8에서 사용하려면 먼저 액세스를 프로비저닝해야 합니다. 두 가지 모두 [요구 사항](#requirements)에 설명되어 있습니다.
* 구독 요금제(Pro/Max/Ultra/Team/Enterprise)의 Claude Code 사용자의 경우, 빠른 모드는 사용량 크레딧을 통해서만 사용 가능하며 구독 속도 제한에 포함되지 않습니다.

## 빠른 모드 전환

Agent Platform에서는 `/fast`와 `fastMode` 설정이 다르게 작동하므로, 대신 [Agent Platform에서 빠른 모드 사용](#use-fast-mode-on-agent-platform)을 따릅니다.

CLI에서 다음 중 한 가지 방법으로 빠른 모드를 전환합니다:

* `/fast`를 입력하고 Space를 눌러 켜거나 끕니다. 그 다음 Enter를 눌러 확인합니다
* 빠른 모드를 지원하는 모델에서 [사용자 설정 파일](https://code.claude.com/docs/ko/settings.md)에 `"fastMode": true`를 설정합니다. 다른 모델에서 이를 설정하면 해당 모델이 그대로 유지되며 빠른 모드는 꺼진 상태로 남습니다. Fable 5.2에서는 Fable 5.2를 사용하는 동안 `/fast`를 실행하기 전까지 이 설정만으로는 효과가 없습니다.

Anthropic API에서는 기본적으로 대화형 세션에서 켠 빠른 모드가 지원되는 모델에서 세션 간에 유지됩니다. Fable 5.2에서는 [Fable 5.2를 사용하는 동안 켠](#switch-models-while-fast-mode-is-on) 경우에만 유지됩니다. 빠른 모드를 각 세션마다 재설정하도록 구성할 수 있습니다. 자세한 내용은 [세션별 옵트인 필요](#require-per-session-opt-in)를 참조합니다.

[클라우드 세션](#use-fast-mode-in-cloud-sessions) 외부에서 [비대화형 모드](https://code.claude.com/docs/ko/headless.md)에서 `-p` 플래그를 사용하면, `/fast`는 [`--settings`](https://code.claude.com/docs/ko/cli-reference#cli-flags) 값에 빠른 모드가 켜져 있는 상태로 시작된 세션에서만 작동합니다. 예를 들어 `claude -p --settings '{"fastMode": true}'`와 같이 사용하면, 토글이 해당 세션에만 적용되며 기본값으로 저장되지 않습니다. `-p` 형식은 Claude Code v2.1.205 이상이 필요합니다. 비대화형 모드의 다른 곳에서는 빠른 모드를 사용할 수 없다는 명령 보고가 나타납니다.

Claude가 작업 중일 때 `/fast`를 실행할 수 있으며, Claude Code는 턴이 끝날 때까지 기다리지 않고 빠른 모드를 전환합니다. Claude Code는 실행 중인 턴을 원래 속도로 완료하므로 속도 변경은 다음 턴부터 적용됩니다. 현재 모델이 빠른 모드를 지원하지 않으면 켜면서 모델도 전환되며, Claude Code는 해당 턴의 다음 요청부터 새 모델을 사용합니다.

최상의 비용 효율성을 위해 대화 중간에 전환하기보다는 세션 시작 시 빠른 모드를 활성화합니다. 자세한 내용은 [비용 트레이드오프 이해](#understand-the-cost-tradeoff)를 참조합니다.

`/fast`로 빠른 모드를 활성화하면:

* Anthropic API에서 현재 모델이 빠른 모드를 지원하지 않으면 Claude Code가 Opus로 전환합니다
* Fable 5.2에서 빠른 모드를 사용하려면 Claude Code v2.1.321 이상이 필요합니다
* 확인 메시지가 표시됩니다: "Fast mode ON"
* 빠른 모드가 활성화되어 있는 동안 프롬프트 옆에 작은 `↯` 아이콘이 나타납니다
* 언제든지 `/fast`를 다시 실행하여 빠른 모드가 켜져 있는지 꺼져 있는지 확인합니다

Anthropic API에서는 Claude Code v2.1.280 이상에서 Opus 5.5가 빠른 모드 기본값입니다. v2.1.280 이전에는 v2.1.219부터 Opus 5로 기본 설정되었습니다.

`/fast`를 다시 실행하여 빠른 모드를 비활성화하면 현재 모델이 유지됩니다. 다른 모델로 전환하려면 `/model`을 사용합니다.

### 빠른 모드가 켜져 있는 동안 모델 전환

빠른 모드는 모델 전환을 따릅니다:

* **전환**: 빠른 모드를 지원하지 않는 모델로 전환하면 Claude Code가 빠른 모드를 끕니다. 여기에는 Opus 4.7이 포함됩니다. v2.1.221 이전에는 Opus 4.7로 전환한 후에도 빠른 모드가 켜져 있었고 API가 요청을 거부했습니다.
* **다시 전환**: 저장된 기본 설정이 켜져 있으면 지원되는 Opus 모델에서 빠른 모드가 다시 켜집니다. [세션별 옵트인](#require-per-session-opt-in)을 사용하는 경우에는 대신 `/fast`를 실행합니다.
* **Fable 5.2로 전환**: Fable 5.2를 사용하는 동안 켠 경우가 아니면 빠른 모드가 꺼집니다. 켜려면 Fable 5.2에서 `/fast`를 실행합니다. [세션별 옵트인](#require-per-session-opt-in)을 설정하지 않은 경우, 빠른 모드를 끄거나 다른 모델에서 켜기 전까지 이 선택이 Anthropic API에서 세션 간에 유지됩니다.

모델 전환이 빠른 모드를 켜거나 끌 때마다 Claude Code는 `Fast mode ON` 또는 `Fast mode OFF` 확인을 표시하며, 빠른 모드가 켜져 있는 동안 `↯` 아이콘이 나타납니다. 이는 `/model`로 전환하든, [`/config model=<model>`](https://code.claude.com/docs/ko/settings)로 전환하든, [원격 제어](https://code.claude.com/docs/ko/remote-control.md)를 통해 연결된 기기에서 전환하든 적용됩니다.

### 클라우드 세션에서 빠른 모드 사용

빠른 모드는 [클라우드 세션](https://code.claude.com/docs/ko/claude-code-on-the-web.md)에서 계정에서 사용 가능할 때 작동합니다. 세션이 Anthropic 관리 인프라에서 실행되든 Anthropic API의 [자체 호스팅 실행기](https://code.claude.com/docs/ko/self-hosted-environments)에서 실행되든 상관없습니다. 세션의 환경에서 Claude Code v2.1.271 이상이 필요합니다.

세션에서 `/fast on`을 입력하여 빠른 모드를 켭니다. 해당 세션에만 켜져 있으며 기본값으로 저장되지 않습니다. [요구 사항](#requirements)은 클라우드 세션에도 적용됩니다.

브라우저의 [claude.ai/code](https://claude.ai/code)에서 메시지 상자의 모델 메뉴에서 빠른 모드를 켜고 끌 수도 있습니다. 메뉴는 플랜에 빠른 모드가 포함되어 있고 선택한 모델이 이를 지원할 때 스위치를 표시합니다.

## 비용 트레이드오프 이해

빠른 모드는 표준 속도보다 토큰당 가격이 높습니다. Anthropic의 요금은 다음과 같습니다:

| 모델 | 입력 (MTok) | 출력 (MTok) |
| - | - | - |
| Fable 5.2 | \$16 | \$80 |
| Opus 5.5 | \$8 | \$40 |
| Opus 5 | \$10 | \$50 |
| Opus 4.8 | \$10 | \$50 |

빠른 모드 가격은 전체 1M 토큰 컨텍스트 윈도우에 걸쳐 고정입니다. 비교할 표준 요금은 [Claude 가격 책정 참고](https://platform.claude.com/docs/ko/about-claude/pricing)를 참조하십시오.

대화에서 빠른 모드를 처음 활성화하면 전체 대화 컨텍스트에 대해 빠른 모드의 캐시되지 않은 입력 토큰 전체 가격을 지불합니다. 대화가 깊어질수록 이 비용이 커지므로, 대화를 시작할 때 빠른 모드를 활성화하면 요금이 가장 적습니다. 빠른 모드와 표준 속도는 [별도의 캐시](https://code.claude.com/docs/ko/prompt-caching.md#turning-on-fast-mode)를 유지하므로, 이후 전환할 때마다 대화의 일부 또는 전체를 다시 캐시되지 않은 상태로 읽습니다.

### 빠른 모드 지출이 표시되는 위치 확인

로그인 방식에 따라 빠른 모드 지출이 다른 위치에 표시되므로, 먼저 [`/status`](https://code.claude.com/docs/ko/commands)를 실행하여 확인하십시오. `Claude Max account`와 같은 `Login method` 행이 표시되면 Claude 구독으로 로그인한 것입니다. 대신 `API key` 행이 표시되면 요청이 Claude Console 조직에 청구됩니다.

* **Pro, Max 및 Ultra**: 사용량 크레딧에서 빠른 모드 비용을 지불합니다. claude.ai의 [**설정 > 사용**](https://claude.ai/settings/usage)으로 이동하면, **사용량 크레딧** 섹션에 이번 달 사용량 크레딧으로 얼마를 지출했는지 표시됩니다. 이 수치에는 빠른 모드가 포함되지만 별도로 분류되지 않습니다.
* **Team 및 Enterprise**: 조직이 사용 크레딧에서 빠른 모드 사용 비용을 지불합니다. 자신의 사용 크레딧 지출을 확인하려면 [`/usage`](https://code.claude.com/docs/ko/costs#check-your-usage-credits-spend)를 실행하십시오. 조직이 해당 지출을 확인하는 위치에 대해서는 [Claude for Teams and Enterprise](https://code.claude.com/docs/ko/costs.md#claude-for-teams-and-enterprise)를 참조하십시오.
* **Claude Console**: 조직이 나머지 API 사용과 함께 빠른 모드 비용을 지불합니다. Console [사용](https://platform.claude.com/usage) 및 [비용](https://platform.claude.com/cost) 페이지에서 **그룹화 기준** 메뉴의 **속도**를 선택하여 빠른 모드를 표준 속도 사용과 분리합니다. 선택한 날짜 범위에 빠른 모드 사용이 포함된 경우에만 해당 옵션이 표시됩니다.

## 빠른 모드 사용 시기 결정

빠른 모드는 응답 지연 시간이 비용보다 중요한 대화형 작업에 가장 적합합니다:

* 코드 변경에 대한 빠른 반복
* 라이브 디버깅 세션
* 긴급 마감이 있는 시간에 민감한 작업

표준 모드는 다음에 더 적합합니다:

* 속도가 덜 중요한 장기 자동 작업
* 배치 처리 또는 CI/CD 파이프라인
* 비용에 민감한 워크로드

### 빠른 모드 대 노력 수준

빠른 모드와 노력 수준 모두 응답 속도에 영향을 미치지만 방식이 다릅니다:

| 설정 | 효과 |
| - | - |
| **빠른 모드** | 동일한 모델 품질, 낮은 지연 시간, 높은 비용 |
| **낮은 노력 수준** | 더 적은 생각 시간, 더 빠른 응답, 복잡한 작업에서 잠재적으로 낮은 품질 |

둘 다 결합할 수 있습니다: 간단한 작업에서 최대 속도를 위해 낮은 [노력 수준](https://code.claude.com/docs/ko/model-config.md#adjust-effort-level)과 함께 빠른 모드를 사용합니다.

## 요구사항

빠른 모드는 다음 모두를 필요로 합니다:

* **지원되는 제공업체**: 빠른 모드는 Anthropic Console API, 사용량 크레딧을 사용하는 Claude 구독 요금제, 그리고 [조건부로](#use-fast-mode-on-agent-platform) Google Cloud의 Agent Platform에서 사용할 수 있습니다. Amazon Bedrock, Microsoft Foundry 또는 AWS의 Claude Platform에서는 사용할 수 없으며, 이러한 제공업체에서 `/fast`는 "Fast mode is not available on this provider"를 표시합니다. Console 조직이 Opus 5 또는 Opus 4.8에서 빠른 모드를 사용하려면 [빠른 모드 액세스도 프로비저닝](#enable-fast-mode-for-your-organization)되어 있어야 합니다.
* **구독 요금제에 대해 사용량 크레딧 활성화**: Pro, Max, Ultra, Team 또는 Enterprise 요금제에서 계정에 [사용량 크레딧](https://code.claude.com/docs/ko/costs.md#add-usage-credits-to-your-subscription)이 활성화되어 있어야 하며, 이를 통해 요금제의 포함된 사용량을 초과하여 청구할 수 있습니다. 활성화될 때까지 `/fast`는 "Fast mode requires usage credits"를 표시합니다. 활성화하는 방법은 요금제에 따라 다릅니다:
  * Pro, Max 및 Ultra에서는 claude.ai의 [**설정 > 사용**](https://claude.ai/settings/usage)의 **사용량 크레딧** 섹션에서 활성화하거나 `/usage-credits`를 실행하여 해당 페이지를 엽니다.
  * Team 및 Enterprise에서는 청구 액세스 권한이 있는 구성원이 [**조직 설정 > 사용**](https://claude.ai/admin-settings/usage)에서 조직에 대해 활성화하고, 액세스 권한이 없는 구성원은 `/usage-credits`를 실행하여 조직의 관리자에게 요청을 보냅니다.

> [!NOTE]
>
> 빠른 모드 사용량은 요금제에 남은 사용량이 있더라도 사용 크레딧에서 직접 인출됩니다.

* **유료 Console 조직**: Claude Console 계정은 사용 크레딧을 사용하지 않으며, 조직은 나머지 API 사용량과 함께 빠른 모드에 대해 토큰당 비용을 지불합니다. Console의 무료 Evaluation 요금제에서 `/fast`는 "Fast mode unavailable during evaluation. Please purchase credits."을 표시합니다. 이를 해결하려면 [Console 청구 설정](https://platform.claude.com/settings/billing)에서 크레딧을 구매합니다.

  Fable 5.2 또는 Opus 5.5에서의 빠른 모드는 조직의 [사용량 티어](https://platform.claude.com/docs/en/api/rate-limits)에도 영향을 받습니다.
* **Team 및 Enterprise의 Owner 활성화**: 빠른 모드는 Team 및 Enterprise 조직에 대해 기본적으로 비활성화됩니다. 사용자가 액세스할 수 있으려면 Owner가 명시적으로 [빠른 모드를 활성화](#enable-fast-mode-for-your-organization)해야 합니다.

> [!NOTE]
>
> 네 가지 조직 설정이 `/fast`로 빠른 모드를 켜는 것을 차단할 수 있습니다:
>
> * **빠른 모드가 활성화되지 않음**: 조직에 대해 빠른 모드가 활성화되지 않은 경우 `/fast`로 빠른 모드를 켜면 "Fast mode has been disabled by your organization."이 표시됩니다.
> * **관리 설정에 의해 빠른 모드가 꺼짐**: 조직이 [`fastMode: false`](https://code.claude.com/docs/ko/settings-reference#fastmode)를 설정하는 [관리 설정](https://code.claude.com/docs/ko/managed-settings.md)을 배포하는 경우 `/fast`로 빠른 모드를 켜면 동일한 "Fast mode has been disabled by your organization" 메시지가 표시됩니다.
> * **세션별 옵트인 필요**: [`fastModePerSessionOptIn: true`](#require-per-session-opt-in)를 설정하는 관리 설정은 대화형 터미널 세션을 제외한 모든 곳에서 `/fast on`을 동일한 메시지로 거부합니다.
> * **빠른 모드 모델이 허용되지 않음**: 조직의 [`availableModels`](https://code.claude.com/docs/ko/model-config#restrict-model-selection) 허용 목록이 `/fast`가 전환하는 모델을 제외하는 경우 빠른 모드를 켜려고 하면 "is not in your organization's allowed models"로 거부됩니다. 빠른 모드를 지원하는 허용된 모델에서 이미 실행 중인 세션에서는 `/fast`가 모델을 전환하는 대신 현재 모델에서 빠른 모드를 활성화합니다.

### 조직에 대해 빠른 모드 활성화

조직이 사용하는 제품에 따라 빠른 모드를 활성화하는 위치가 달라집니다:

* **Console** (API 고객): 관리자가 [Claude Code 기본 설정](https://platform.claude.com/claude-code/preferences)에서 활성화합니다
* **Claude AI** (Team 및 Enterprise): Owner가 [**조직 설정 > Claude Code**](https://claude.ai/admin-settings/claude-code)에서 활성화합니다

Claude Opus 5 또는 Claude Opus 4.8을 사용하는 Console 조직은 [Claude API의 빠른 모드](https://platform.claude.com/docs/en/build-with-claude/fast-mode)에 설명된 대로 프로비저닝된 액세스도 필요합니다. 해당 액세스가 없으면 이러한 모델에 대한 빠른 모드 요청은 [빠른 모드 속도 제한](#handle-rate-limits)에 도달하며, 액세스가 프로비저닝될 때까지 표준 속도로 대체됩니다.

빠른 모드를 완전히 비활성화하는 또 다른 옵션은 `CLAUDE_CODE_DISABLE_FAST_MODE=1`을 설정하는 것입니다. [환경 변수](https://code.claude.com/docs/ko/env-vars.md)를 참조합니다.

### Agent Platform에서 빠른 모드 사용

[Google Cloud의 Agent Platform](https://code.claude.com/docs/ko/google-vertex-ai.md)에서는 대화형 세션에서 `/fast`를 사용하거나 [비대화형 모드](https://code.claude.com/docs/ko/headless.md)에서 실행 플래그를 사용하여 Fable 5.2에 대해 빠른 모드를 켤 수 있습니다. Claude Code v2.1.322 이상이 필요합니다.

빠른 모드를 사용하려면 Fable 5.2의 [리전](https://code.claude.com/docs/ko/google-vertex-ai.md#region-configuration)이 `global`, `us` 또는 `eu`여야 합니다. 다른 리전에서는 `/fast`가 `Fast mode needs Vertex region global, us or eu`를 표시하고, `claude -p`는 표준 속도로 실행됩니다. Claude Code를 시작하기 전에 셸에서 리전을 설정합니다. 예를 들어 `global`로 설정하려면 다음과 같습니다:

```bash theme={null}
export VERTEX_REGION_CLAUDE_FABLE_5_2=global
```

그런 다음 빠른 모드를 켭니다:

* **대화형 세션에서**: `/fast`를 실행합니다. Opus 모델이나 Agent Platform에서 빠른 모드를 지원하지 않는 다른 모델에서 Fable 5.2로 전환됩니다. 빠른 모드는 기본값으로 저장되지 않습니다.
* **비대화형 모드에서**: Fable 5.2를 [`--model`](https://code.claude.com/docs/ko/cli-reference#cli-flags)로, 빠른 모드를 [`--settings`](https://code.claude.com/docs/ko/cli-reference#cli-flags)로 전달합니다. 예: `claude -p "Summarize this project" --model claude-fable-5-2 --settings '{"fastMode": true}'`

Agent Platform에서는 사용자, 프로젝트, 로컬 또는 관리형 설정의 `"fastMode": true`가 아무런 효과가 없습니다.

Agent Platform이 빠른 모드를 거부하면 Claude Code는 표준 속도로 대체됩니다. 그러면 대화형 세션에 다음 터미널 메시지 중 하나가 표시됩니다:

* `Using standard speed on Fable 5.2 · fast mode wasn't available`: 빠른 모드를 다시 시도하려면 `/fast on`을 실행합니다
* `Fast mode paused: your cloud provider refused a fast request · trying again in 30m`: Agent Platform이 빠른 모드 요청에 403 또는 404 오류로 응답했습니다. 더 빨리 다시 시도하려면 `/fast on`을 실행합니다. Claude Code v2.1.323 이상이 필요합니다.

### 프록시 및 LLM 게이트웨이 뒤에서 빠른 모드 사용

Anthropic API에서 빠른 모드를 제공하기 전에 Claude Code는 `api.anthropic.com`에 직접 요청하여 조직의 빠른 모드 가용성을 확인합니다. 확인은 [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/ko/llm-gateway-connect#set-the-base-url-and-credential)을 따르지 않으므로, Claude 트래픽을 [LLM 게이트웨이](https://code.claude.com/docs/ko/llm-gateway)를 통해 라우팅하고 `api.anthropic.com`에 대한 직접 송신을 차단하는 네트워크에서는 추론 요청이 작동하더라도 확인이 실패합니다.

확인은 구성된 [HTTP 프록시](https://code.claude.com/docs/ko/network-config.md#proxy-configuration)를 사용하므로 네트워크 차단은 프록시를 통해서도 `api.anthropic.com`에 도달할 수 없는 경우에만 확인을 실패합니다. 조직에서 빠른 모드가 활성화되어 있는데 `/fast`가 다르게 표시하는 경우, 다음 사례 중에서 표시된 메시지를 찾습니다.

#### Fast mode unavailable due to network connectivity issues

예를 들어 네트워크가 `api.anthropic.com`을 차단하여 가용성 확인이 실패했으며, 요청은 표준 속도로 실행됩니다. 과거에 성공한 확인은 캐시된 결과에서 계속 작동하므로 차단된 확인은 주로 새 설치에 영향을 미칩니다.

빠른 모드를 복원하려면 `api.anthropic.com`에 대한 직접 송신을 허용 목록에 추가하거나 `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1`을 설정합니다. 이 변수는 실패한 확인을 사용 가능한 것으로 처리하면서도 "disabled by your organization" 응답은 여전히 준수합니다.

#### Fast mode is currently unavailable

게이트웨이 뒤에서는 Claude Code가 가용성 확인을 보내지 않고 캐시된 이전의 성공한 확인도 없는 다음 구성에 해당하는지 확인합니다:

* `ANTHROPIC_BASE_URL`이 게이트웨이를 가리키도록 하고 [`ANTHROPIC_API_KEY`](https://code.claude.com/docs/ko/llm-gateway-connect#set-the-base-url-and-credential)를 Anthropic API 키 형식이 아닌 게이트웨이 발급 키로 설정한 경우입니다.
* [`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/ko/env-vars)을 설정하여 Claude Code가 확인을 건너뛰는 경우입니다.

두 구성 모두에서 빠른 모드를 복원하려면 `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1`을 설정합니다.

#### Fast mode has been disabled by your organization

게이트웨이 뒤에서는 조직에서 빠른 모드가 활성화되어 있더라도 다음 구성 중 하나에서 이 메시지가 표시될 수 있습니다:

* claude.ai 로그인, API 키, 캐시된 성공한 확인 없이 [`ANTHROPIC_AUTH_TOKEN`](https://code.claude.com/docs/ko/llm-gateway-connect#set-the-base-url-and-credential)만으로 인증하는 경우입니다. 이 경우 Claude Code는 요청을 보내지 않고 빠른 모드를 조직에서 비활성화한 것으로 처리합니다.
* 프록시가 확인을 가로채고 자체 페이지로 응답하는 경우입니다. 예를 들어 TLS 검사 프록시가 HTTP 200 차단 페이지를 반환하는 경우입니다. Claude Code는 해당 페이지를 조직에서 빠른 모드가 비활성화되었다고 말하는 응답으로 읽습니다.

두 경우 모두 어느 쪽에도 적용되지 않는 `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` 대신, 확인을 완전히 건너뛰는 `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK=1`을 설정합니다.

> [!NOTE]
>
> 건너뛰기 변수는 클라이언트 측 확인만 변경합니다. 조직에서 빠른 모드가 비활성화되면 API는 이 변수의 설정 여부와 관계없이 빠른 모드 요청을 거부합니다. 그러면 Claude Code는 요청을 표준 속도로 재시도하고, 빠른 모드를 끄며, `/fast`는 조직에서 빠른 모드를 비활성화했다고 보고합니다.

### 세션별 옵트인 필요

Anthropic API에서는 기본적으로 사용자가 대화형 세션에서 켠 빠른 모드가 지원되는 모델에서 세션 간에 유지됩니다. Fable 5.2에서는 사용자가 [Fable 5.2를 사용하는 동안 켠](#switch-models-while-fast-mode-is-on) 경우에만 유지됩니다.

모든 세션이 빠른 모드가 꺼진 상태로 시작되도록 하려면 [설정 파일](https://code.claude.com/docs/ko/settings.md#where-settings-live)에서 `fastModePerSessionOptIn`을 `true`로 설정합니다. 그러면 사용자는 각 세션에서 `/fast`로 빠른 모드를 활성화합니다. [Team](https://claude.com/pricing?utm_source=claude_code\&utm_medium=docs\&utm_content=fast_mode_teams#team-&-enterprise) 또는 [Enterprise](https://anthropic.com/contact-sales?utm_source=claude_code\&utm_medium=docs\&utm_content=fast_mode_enterprise) 요금제의 Owner는 [서버 관리 설정](https://code.claude.com/docs/ko/server-managed-settings.md)을 통해 조직 전체에 배포할 수 있습니다.

```json theme={null}
{
  "fastModePerSessionOptIn": true
}
```

이는 사용자가 여러 동시 세션을 실행하는 조직에서 비용을 제어하는 데 유용합니다. 사용자의 빠른 모드 기본 설정은 여전히 저장되므로 이 설정을 제거하면 기본 지속 동작이 복원됩니다.

관리 설정이 키를 설정할 때 `/fast on`은 대화형 터미널 세션에서만 작동합니다. [비대화형 모드](https://code.claude.com/docs/ko/headless.md), [VS Code 확장](https://code.claude.com/docs/ko/vs-code.md) 및 [클라우드 세션](#use-fast-mode-in-cloud-sessions)을 포함한 다른 모든 곳에서는 조직에서 빠른 모드를 비활성화했다는 메시지로 거부됩니다.

## 속도 제한 처리

빠른 모드는 표준 속도와 별도의 속도 제한을 가집니다. Console 조직의 경우 Claude Platform의 [속도 제한](https://platform.claude.com/docs/en/api/rate-limits) 페이지에서 이에 대해 설명합니다. 빠른 모드 속도 제한에 도달하면:

1. 빠른 모드가 자동으로 표준 속도로 폴백됩니다
2. `↯` 아이콘이 회색으로 변하여 쿨다운을 나타냅니다
3. 표준 속도 및 가격으로 계속 작업합니다
4. 쿨다운이 만료되면 빠른 모드가 자동으로 다시 활성화됩니다

쿨다운을 기다리지 않고 빠른 모드를 수동으로 비활성화하려면 `/fast`를 다시 실행합니다.

세션 중에 사용 크레딧이 부족하면 Claude Code는 거부된 각 빠른 모드 요청을 표준 속도 및 가격으로 재시도하므로 계속 작업할 수 있으며 쿨다운이 없습니다. 거부 사항을 보는 방식은 세션 유형에 따라 다릅니다:

* 대화형 세션에서 Claude Code는 "Fast mode disabled · Out of usage credits" 알림을 표시하고 빠른 모드를 끕니다. 저장된 빠른 모드 기본 설정은 변경되지 않습니다. `/fast`를 실행하여 빠른 모드를 다시 켭니다.
* `--output-format stream-json`을 사용하는 [비대화형 모드](https://code.claude.com/docs/ko/headless.md)와 Agent SDK를 통해서는 Claude Code가 메시지 스트림에서 동일한 텍스트를 subtype이 `notification`인 `system` 메시지로 내보냅니다. 이 메시지는 사용량 크레딧이 부족한 동안 턴당 한 번씩 전달됩니다. 빠른 모드는 켜진 상태로 유지됩니다.

## 연구 미리보기

Claude Opus 5 및 Claude Opus 4.8의 빠른 모드는 리서치 프리뷰 기능입니다. 이는 다음을 의미합니다:

* 기능은 피드백에 따라 변경될 수 있습니다
* 가용성 및 가격 책정은 변경될 수 있습니다
* 기본 API 구성이 진화할 수 있습니다

Anthropic 지원을 통해 문제 또는 피드백을 보고합니다.

## 참고 항목

* [모델 구성](https://code.claude.com/docs/ko/model-config.md): 모델 전환 및 노력 수준 조정
* [비용 효과적으로 관리](https://code.claude.com/docs/ko/costs.md): 토큰 사용량 추적 및 비용 감소
* [상태 줄 구성](https://code.claude.com/docs/ko/statusline.md): 모델 및 컨텍스트 정보 표시
