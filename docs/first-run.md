# First Run, Configuration, and Verification

## Initial setup

Run the setup wizard:

```bash
hermes setup
```

Read each prompt and choose the configuration appropriate for your machine. The exact wizard options can change; follow the prompts and current official quickstart.

To select or change the model provider later:

```bash
hermes model
```

## Verify the basic agent first

Start Hermes:

```bash
hermes
```

Complete a simple text conversation. If this does not work, resolve provider authentication and model selection before enabling additional features.

## Configure tools deliberately

Depending on the installed version, useful commands include:

```bash
hermes tools
hermes config
hermes doctor
```

Check `hermes --help` and the official docs for the exact commands supported by your version. Enable only tools you need. Terminal, file access, browser, MCP servers, messaging integrations, and automation can grant significant capabilities.

## Optional next steps

After basic chat works, consult the official docs before configuring:
- Gateway and messaging integrations.
- Skills and memory.
- MCP servers.
- Browser and terminal tools.
- Background services and remote access.

Do not configure everything at once. Add one capability, test it, and review its permissions before continuing.
