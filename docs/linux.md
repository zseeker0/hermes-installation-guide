# Install Hermes on Linux and Ubuntu

## Before you begin

Use a supported Linux distribution and check the current platform requirements in the official guide: https://hermesagent.com/docs/getting-started/installation

Run the installer as the ordinary user who will own and run Hermes. Avoid installing the agent as root unless the official documentation specifically describes that deployment.

## Installation

The official quickstart currently documents this Linux command:

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

This downloads and executes a remote script. Confirm the domain is official and review the script first if you require a cautious installation. Follow the official guide for prerequisites, supported options, and non-interactive/server installations.

Reload the shell if needed:

```bash
source ~/.bashrc
# or, for zsh:
source ~/.zshrc
```

Verify and start:

```bash
hermes --help
hermes
```

## Ubuntu Server / headless use

- Install and run Hermes under a dedicated, unprivileged Linux user where practical.
- Keep its home directory and configuration owned by that user.
- Do not expose the gateway or management ports publicly by default.
- Configure a persistent service only after interactive setup works and you understand the official gateway/service instructions.
- If using SSH or Tailscale, restrict access to trusted devices and users.

## Troubleshooting

Check the official installation guide and run the diagnostic command documented by your installed Hermes version. Do not delete the Hermes data directory as a generic repair step; it may contain configuration and user data.
