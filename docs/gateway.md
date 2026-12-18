# Hermes Gateway and AI Provider Connections

This guide explains two separate parts of Hermes that are easy to confuse:

1. **AI model provider:** the service that supplies the model answering prompts, such as OpenAI ChatGPT/Codex or Anthropic Claude.
2. **Messaging Gateway:** the background Hermes process that connects your agent to Telegram, Discord, Slack, WhatsApp, Signal, and other supported messaging platforms.

The Messaging Gateway does not turn ChatGPT or Claude into a messaging platform. Configure the model provider first, then configure the gateway only if you want to reach Hermes through a messaging app.

Official references:
- [AI providers](https://hermesagent.com/docs/integrations/providers)
- [Messaging Gateway](https://hermesagent.com/docs/user-guide/messaging)
- [Security](https://hermesagent.com/docs/user-guide/security)
- [Quickstart](https://hermesagent.com/docs/getting-started/quickstart)

## Part A — Connect ChatGPT / OpenAI or Claude

Open a terminal and run:

```bash
hermes model
```

On Windows, run the same command in PowerShell.

Choose the provider and authentication method displayed by your installed Hermes version.

### OpenAI / ChatGPT

The provider picker documents an OpenAI Codex option that signs in through ChatGPT OAuth and uses Codex models. This is distinct from using an OpenAI API key.

For direct API access, choose the OpenAI API provider and use your own API account key through the supported secure setup. API usage is billed separately; a ChatGPT subscription does not automatically include OpenAI API credits.

### Anthropic / Claude

Hermes supports Anthropic through its provider integration. Current documentation describes Claude Max OAuth with extra usage credits, and direct Anthropic API-key authentication. The Claude OAuth route has plan and extra-usage requirements; Claude Pro alone is not supported by that OAuth route. Direct API-key usage is billed through the Anthropic API account.

Do not assume a subscription login and API billing are interchangeable. Read the current provider page before selecting a method.

### Verify the model connection

1. Complete the provider's own sign-in or secure key setup.
2. Confirm the selected provider and model in Hermes.
3. Start Hermes and send a harmless test prompt.
4. Resolve model or authentication errors before setting up messaging.

Never paste API keys, OAuth tokens, or authentication files into chat, screenshots, GitHub issues, or this repository.

## Part B — Configure the Messaging Gateway

Only do this if you want to talk to Hermes through a messaging platform. The gateway can have access to powerful tools, so restrict who can contact it.

### 1. Configure a messaging platform

Run:

```bash
hermes gateway setup
```

On Windows, run this in PowerShell. Follow the interactive wizard for a platform you use, such as Telegram or Discord. Create bot credentials through that platform's official developer interface and enter them locally when prompted. Never commit bot tokens.

### 2. Restrict access

Use the platform-specific allowlist or the gateway's DM pairing flow. The default behavior denies unknown users unless they are allowed or paired.

Do **not** enable allow-all access for a bot that has terminal, file, browser, or other powerful tools. Review the official Security and Messaging documentation for platform-specific authorization and admin permissions.

### 3. Start and check the gateway

Run:

```bash
hermes gateway
```

This runs the gateway in the foreground for a test. In another terminal, or after stopping the foreground process, use the service commands below for background operation.

### 4. Install as a background service

**Windows (PowerShell):**

```powershell
hermes gateway install
hermes gateway start
hermes gateway status
```

Windows uses Task Scheduler, with a Startup-folder fallback. It starts at user login, not before login. No administrator rights are normally required.

**Linux (user service):**

```bash
hermes gateway install
hermes gateway start
hermes gateway status
```

For a Linux system-wide boot service, the official documentation describes a separate command:

```bash
sudo hermes gateway install --system
```

Use the system service only when you understand which account owns the service and its Hermes home directory.

### 5. Stop or remove the service

```bash
hermes gateway stop
hermes gateway status
hermes gateway uninstall
```

Check the official platform guide for supported commands and behavior in your installed version.

## Troubleshooting checklist

- Confirm a normal Hermes CLI conversation works before debugging messaging.
- Re-run `hermes model` to inspect provider selection and authentication.
- Run `hermes gateway status` to inspect gateway service state.
- Check that the messaging platform's bot credentials are valid and belong to your own bot.
- Check platform allowlists and pairing approvals.
- Review logs locally and redact tokens, IDs, personal messages, and other sensitive data before sharing.

## Security checklist

- Use your own provider accounts and bot credentials.
- Keep credentials in Hermes' local credential store or the documented local secret file; never in Git.
- Restrict gateway users with allowlists or DM pairing.
- Do not expose administrative interfaces or gateway ports publicly without a separate security design.
- Enable only the tools and permissions needed by the bot.
- Ask for approval before destructive actions or changes to firewall/network exposure.
