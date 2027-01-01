# Pirsch AI

Pirsch AI answers questions about your statistics and creates reports and charts for you. Ask questions like "How many visitors did I have last week compared to the week before?", "Which pages have the highest bounce rate?", or "Create a report for December with charts" and get an answer within seconds.

::: info
Pirsch AI is a Pirsch Plus feature. Each Pirsch Plus subscription includes a [budget](/billing#pirsch-ai-budget) for Pirsch AI per billing period.
:::

## Asking Questions

Pirsch AI is available on the dashboard, funnel, and session pages. Click the input field at the bottom of the page (or press <kbd>Ctrl</kbd> + <kbd>K</kbd>, or <kbd>⌘</kbd> + <kbd>K</kbd> on macOS), type your question, and press <kbd>Enter</kbd>. On mobile devices, tap the button in the bottom right corner. The window can be minimized at any time and the conversation is continued when you open it again.

![Pirsch AI Window](/static/advanced/ai/pirsch-ai.png)

Pirsch AI uses the period selected on the dashboard, unless you ask for a different one, and knows about the filter you have selected. It reads your statistics, conversion goals, and funnels, and can combine them to answer more complex questions, like comparing periods, analyzing traffic sources, or calculating conversions.

Answers can contain tables and charts. Charts can be downloaded as images using the icon in the top right corner of the chart. The copy icon below an answer copies it as text (Markdown).

Pirsch AI only answers questions about the statistics of your dashboard and Pirsch Analytics. It can't change any settings or data. As with any AI, answers can contain mistakes, so please verify important numbers on the dashboard.

## Conversations and History

Conversations are stored for your account and the dashboard. Other members of the dashboard can't see them. When you reload the page, the conversation you used last is loaded again.

Click the refresh icon in the top right corner of the window to start a new conversation. The previous conversation is kept in the history, which you can open using the clock icon. Select a conversation to continue it or click the trash icon to delete it.

![Pirsch AI History](/static/advanced/ai/pirsch-ai-history.png)

## Access

Pirsch AI is available to the owner of a dashboard, members, and [API clients](/api-sdks/api#pirsch-ai) with the `ai:r` permission. The predefined roles admin, editor, and viewer include it. To prevent members or clients from using Pirsch AI, assign a custom role without the "Pirsch AI" permission.

Pirsch AI can't be used on public dashboards or with access links, even by members of the dashboard.

## Privacy

Pirsch AI uses the [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/). The AI models run in Hetzner's own data centers in the EU. Hetzner doesn't store questions or answers (zero data retention) and doesn't use them to train models. Your statistics are never shared with other AI providers.

To answer a question, the question, the previous messages of the conversation, and the statistics Pirsch AI requests are sent to the Hetzner Inference API. Pirsch Analytics only collects anonymous statistics, so no personal data about your visitors is processed. The conversations are stored in our database until you delete them or your account. See [privacy](/privacy#pirsch-ai) for details.
