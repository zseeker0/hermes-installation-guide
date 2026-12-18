# Install Hermes on Windows

## Supported paths

The official Hermes project provides a native Windows installer. The current documentation may also describe a Desktop package and Windows version requirements; check the official installation page before choosing a path.

Official guide: https://hermesagent.com/docs/getting-started/installation

## Native PowerShell installation

1. Open PowerShell as your normal user unless the official guide explicitly requires elevation.
2. Review the current official installation instructions and installer source.
3. The official quickstart currently documents this command for native Windows:

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

This downloads and runs a remote installer. Only run it after verifying that the URL is the official Hermes domain and you accept the risk of executing downloaded code. For a more cautious workflow, download the script from the official source, inspect it, then follow the official documented installation procedure.

4. Close and reopen PowerShell if the installer changed PATH.
5. Verify the command is available:

```powershell
hermes --help
hermes
```

6. Complete the first-run setup and provider selection. See [First run](first-run.md) and [Providers](providers.md).

## Windows notes

- Native Windows and WSL2 are different installation environments. If using WSL2, follow the Linux guide inside the WSL distribution.
- Do not run the installer as Administrator by default; use the least privilege required by the official instructions.
- Do not disable Defender or other security software as a routine workaround.
- If PowerShell cannot find `hermes`, reopen the terminal and check the installer's documented PATH location.
- For errors, consult the official troubleshooting documentation and include only sanitized logs in support requests.
