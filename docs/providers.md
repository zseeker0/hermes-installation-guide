# Connect an AI Provider

Hermes supports multiple cloud and local model providers. The exact list and authentication flows change, so use the official provider documentation:

https://hermesagent.com/docs/integrations/providers

## Choose a provider

After installing, run:

```bash
hermes model
```

Follow the interactive prompts to select a provider, authentication method, and model. Use your own account.

## OpenAI / ChatGPT

The provider menu may offer different OpenAI authentication methods. Read the current prompts carefully:

- A ChatGPT/Codex subscription sign-in is not the same thing as API-key billing.
- Using an OpenAI API key generally requires an API account with its own billing and usage limits.
- Do not assume a ChatGPT subscription includes API credits.
- Never paste an API key into a public repository, issue, screenshot, or chat.

Choose only the authentication method actually offered by your installed Hermes version and your account. Follow the official provider page for current setup details.

## Other providers

The official provider list may include Anthropic Claude, OpenRouter, Google Gemini, DeepSeek, local model endpoints, and other compatible services. Availability and login options can change.

## Verify

1. Confirm the provider and model shown by Hermes.
2. Start a normal conversation.
3. Ask a simple question and confirm a response.
4. If authentication fails, check the provider's official account status, model availability, and Hermes documentation. Do not share tokens or full environment files when asking for help.
