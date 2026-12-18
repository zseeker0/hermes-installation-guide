# Install Hermes Agent on Windows

Hermes supports native Windows 10 and Windows 11 installations. WSL2 is optional; it is not required for the native Windows path.

Official references:
- [Windows (Native) guide](https://hermesagent.com/docs/user-guide/windows-native)
- [Installation guide](https://hermesagent.com/docs/getting-started/installation)
- [Quickstart](https://hermesagent.com/docs/getting-started/quickstart)

## 1. Choose an installation method

**Recommended for a desktop user:** use the official Hermes Desktop installer from the Hermes website if you want both the desktop application and command-line tools.

**Command-line installation:** use the native PowerShell installer below.

## 2. Install from PowerShell

1. Open PowerShell or Windows Terminal as your normal Windows user. Administrator rights are not normally required.
2. Confirm that you are using the official Hermes documentation and installer URL.
3. Run the current native Windows install command documented by Hermes:

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

This command downloads and executes a remote script. Review the official installation page and understand that risk before running it. For a cautious installation, download the installer from the official source, inspect it, and follow the documented procedure.

The native installer places Hermes under your user-local application data (currently `%LOCALAPPDATA%\hermes\`) and adds the command to your user PATH. It should not need an elevated administrator shell.

4. Close and reopen PowerShell or Windows Terminal so the updated PATH is loaded.

## 3. Verify the installation

Run:

```powershell
hermes --help
hermes
```

Complete the first-run prompts. If Hermes cannot be found, open a new terminal and consult the Windows Native guide for PATH troubleshooting. Do not randomly delete installation folders or change system-wide PATH entries.

## 4. Connect your AI provider

From a terminal, run:

```powershell
hermes model
```

Choose an authentication option actually offered by your installed version. See [AI Providers](providers.md) for the difference between ChatGPT/Codex subscription sign-in and OpenAI API billing, and for Claude authentication requirements.

## 5. Run the messaging gateway in the background

The Hermes messaging gateway is separate from the model provider. It lets you connect Hermes to messaging platforms such as Telegram or Discord. It does not connect a ChatGPT or Claude account; those are configured in `hermes model`.

After a basic Hermes chat works, configure any messaging platform you actually intend to use:

```powershell
hermes gateway setup
```

Review the platform-specific official guide and keep bot tokens private. Then install the gateway to start at Windows sign-in:

```powershell
hermes gateway install
hermes gateway start
hermes gateway status
```

On Windows, the installer uses Windows Task Scheduler (with a Startup-folder fallback) and normally does not require administrator rights. The task starts at user login, not before anyone signs in.

To stop or remove it:

```powershell
hermes gateway stop
hermes gateway uninstall
```

Only install the background gateway if you need messaging integrations or another gateway-dependent feature. A normal local CLI chat does not require it.

## 6. Native Windows versus WSL2

- **Native Windows:** Hermes runs directly in Windows; use PowerShell commands and the native Windows guide.
- **WSL2:** Hermes runs inside a Linux distribution; follow [Linux installation](linux.md) from the WSL terminal. Windows and WSL installations have separate environments and configuration directories.

Do not mix Windows paths, credentials, or service instructions with the WSL installation.

## 7. Security and troubleshooting

- Use a standard user account; do not elevate without a documented reason.
- Do not disable Microsoft Defender or other endpoint protection as a routine fix.
- Never share provider tokens, bot tokens, `.env` files, or full authentication files.
- Keep messaging gateway access restricted with allowlists or DM pairing. Do not enable open access for a bot with terminal tools.
- If the gateway is not running, inspect `hermes gateway status` and consult the official Messaging Gateway guide before changing scheduled tasks manually.
- For current Windows limitations and known issues, use the official Windows Native guide.

## Related guides

- [First-run configuration](first-run.md)
- [AI provider setup](providers.md)
- [Messaging Gateway](gateway.md)
- [Security policy](../SECURITY.md)
