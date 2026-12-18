# Hermes Agent Installation & Setup Guide

A practical, security-first guide for installing [Hermes Agent](https://github.com/NousResearch/hermes-agent) on Windows and Linux, connecting an AI model provider, and optionally enabling the messaging gateway.

> **Keep this guide current:** Hermes changes frequently. The official documentation is authoritative for current requirements, commands, supported providers, and platform limitations. Check it before every installation.

## Start here

1. Choose your platform: [Windows](docs/windows.md) or [Linux / Ubuntu](docs/linux.md).
2. Install Hermes using the official installer.
3. Run `hermes setup` and choose your initial setup path.
4. Configure ChatGPT/Codex, Claude, or another model provider with `hermes model`.
5. Verify a normal chat works.
6. If you want Telegram, Discord, or another messaging app, configure the separate [Messaging Gateway](docs/gateway.md).

## Documentation

- [Windows installation and background gateway](docs/windows.md)
- [Linux and Ubuntu installation](docs/linux.md)
- [AI providers: ChatGPT/OpenAI, Claude, and others](docs/providers.md)
- [Hermes Gateway: messaging integrations and service setup](docs/gateway.md)
- [First-run configuration and verification](docs/first-run.md)
- [Security checklist](SECURITY.md)
- [Instructions for AI agents](AGENTS.md)

## Important distinction

An **AI provider** supplies the model used by Hermes. The **Messaging Gateway** connects Hermes to messaging platforms such as Telegram and Discord. Configure the provider with `hermes model`; configure messaging integrations with `hermes gateway setup`. They are separate components.

## Official references

- [Hermes documentation](https://hermesagent.com/docs)
- [Installation](https://hermesagent.com/docs/getting-started/installation)
- [Windows Native guide](https://hermesagent.com/docs/user-guide/windows-native)
- [Quickstart](https://hermesagent.com/docs/getting-started/quickstart)
- [AI providers](https://hermesagent.com/docs/integrations/providers)
- [Messaging Gateway](https://hermesagent.com/docs/user-guide/messaging)
- [Hermes Agent source repository](https://github.com/NousResearch/hermes-agent)

## Project status and safety

This repository is an independent educational guide, not an official Nous Research project. It contains no personal backups, credentials, API keys, environment files, private keys, or machine-specific configuration. Each person must use their own accounts and credentials.

Installation commands download and execute third-party software. Read the official instructions, inspect scripts when appropriate, and understand the permissions before running them. Never paste secrets into chat or commit them to Git.
