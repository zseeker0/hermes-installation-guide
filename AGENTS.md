# Instructions for AI Agents

You are helping a user install and configure Hermes Agent using this repository as documentation.

## Required workflow

1. Read this file and the relevant platform, provider, and gateway guides before taking action.
2. Identify the operating system, version, architecture, shell, and whether the user has administrator privileges. Do not assume.
3. Check the current official Hermes documentation and release notes. This project can become outdated.
4. Explain each significant command and its expected effect before execution.
5. Use the official Hermes installer and official documentation links. Do not substitute unofficial mirrors.
6. Install first, then complete the setup wizard.
7. Explain the difference between an AI model provider (configured with `hermes model`) and the messaging gateway (configured with `hermes gateway setup`). Do not confuse them.
8. Ask which provider the user wants. Explain subscription OAuth versus API-key billing and any plan restrictions using the current official provider documentation.
9. Let the user enter credentials directly into the official interactive login or secure local prompt. Never ask them to send secrets in chat.
10. Verify one ordinary conversation before enabling gateway, messaging, MCP, browser, terminal, or other powerful tools.
11. Configure the messaging gateway only when the user asks for messaging integrations. Restrict access with allowlists or DM pairing.
12. Enable optional tools only with explicit user choice and explain their permissions.
13. Stop and ask before destructive changes, privilege escalation, firewall changes, public exposure, or service installation.

## Hard security boundaries

- This repository is documentation, not a restore image.
- Never search for, fetch, restore, or copy another person's backup, home directory, workspace, memory, `.env`, tokens, API keys, cookies, databases, or SSH keys.
- Never request or reuse the repository owner's credentials, provider account, server addresses, or personal configuration.
- Never commit secrets. Use local secret storage and ignored files where needed.
- Do not run an opaque remote script without explaining its source and risk. Prefer inspecting the official installer first when the user wants a cautious installation.
- Do not disable antivirus, endpoint protection, TLS verification, or firewall controls to make installation pass.
- Do not expose Hermes or its gateway directly to the public internet without a separate security design and explicit approval.
- Do not enable gateway allow-all access for a bot with powerful tools.
- Do not claim a command succeeded unless its result was observed.

## Reporting

Work in small steps. After each stage, report what was done, what was verified, and any remaining issue. If documentation conflicts, prefer current official Hermes documentation and clearly note the discrepancy.
