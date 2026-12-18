# Connect an AI Provider

Hermes supports multiple cloud and local model providers. The exact list and authentication flows change, so use the official provider documentation:

https://hermesagent.com/docs/integrations/providers

## Choose a provider

After installing, run:

```bash
hermes model
```

On Windows, run the same command in PowerShell. Follow the interactive prompts to select a provider, authentication method, and model. Use your own account.

## OpenAI / ChatGPT

The current provider documentation lists **OpenAI Codex** as a ChatGPT OAuth sign-in option using Codex models. It also lists **OpenAI API (direct)** as a separate API-key provider.

- ChatGPT/Codex subscription sign-in and OpenAI API-key billing are different authentication and billing paths.
- An OpenAI API key requires an API account and is billed according to that account's API usage.
- Do not assume a ChatGPT subscription includes API credits.
- Never paste an API key or OAuth token into a public repository, issue, screenshot, or chat.

## Anthropic / Claude

Current Hermes documentation describes Anthropic authentication options including Claude Max OAuth with extra usage credits and direct Anthropic API-key access.

- The documented Claude OAuth path requires Claude Max plus purchased extra usage credits; Claude Pro alone is not eligible for that OAuth route.
- Direct Anthropic API-key use is billed through the Anthropic API account.
- Check the current official provider documentation before choosing a route, because supported plans and authentication behavior can change.

## Other providers

The official provider list may include OpenRouter, Google Gemini, DeepSeek, local model endpoints, and other compatible services. Availability and login options can change.

## Verify

1. Confirm the provider and model shown by Hermes.
2. Start a normal conversation.
3. Ask a simple question and confirm a response.
4. If authentication fails, check the provider's official account status, model availability, and Hermes documentation. Do not share tokens or full environment files when asking for help.

## Related guide

See [Hermes Gateway](gateway.md) for the separate messaging gateway setup. The gateway is not the same thing as connecting an AI model provider.
