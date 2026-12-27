<div align="center">

<img src="assets/readme-banner.png" alt="OpenCode CLI Toolkit — Install, Configure, Operate, Automate" width="100%" />

<p><strong>A practical, community-maintained reference for installing, configuring, operating, and automating OpenCode CLI v2.</strong></p>

<p>
  <img src="https://img.shields.io/badge/OpenCode-v2-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="OpenCode v2" />
  <img src="https://img.shields.io/badge/License-MIT-7C3AED?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Platforms-Linux%20%7C%20macOS%20%7C%20Windows%20%7C%20Termux-6D28D9?style=for-the-badge" alt="Supported platforms" />
  <a href="https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/stargazers"><img src="https://img.shields.io/github/stars/MuhammadOsamaNawab/opencode-cli-toolkit?style=for-the-badge&color=7C3AED" alt="GitHub stars" /></a>
  <a href="https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/commits/main"><img src="https://img.shields.io/github/last-commit/MuhammadOsamaNawab/opencode-cli-toolkit?style=for-the-badge&color=6D28D9" alt="Last commit" /></a>
</p>

<p>
  <a href="https://opencode.ai/docs/">Documentation</a> &nbsp;|&nbsp;
  <a href="https://github.com/anomalyco/opencode">Official OpenCode Source</a> &nbsp;|&nbsp;
  <a href="https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/issues">Issues</a> &nbsp;|&nbsp;
  <a href="https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/discussions">Discussions</a>
</p>

</div>

---

> **Version scope:** This guide targets the OpenCode **v2 CLI** and is maintained as an independent community reference. OpenCode changes frequently. Check the official documentation and the `--help` output from your installed version before relying on a command in production. This project is not affiliated with or endorsed by the OpenCode maintainers.

## Table of contents

- [What is OpenCode?](#what-is-opencode)
- [Key features](#key-features)
- [Installation](#installation)
  - [Linux and Ubuntu](#linux-and-ubuntu)
  - [Termux and Android](#termux-and-android)
  - [macOS](#macos)
  - [Windows](#windows)
  - [Verify installation](#verify-installation)
- [First-time setup](#first-time-setup)
- [CLI command reference](#cli-command-reference)
  - [Main CLI and TUI](#main-cli-and-tui)
  - [Run and serve](#run-and-serve)
  - [Sessions](#sessions)
  - [Authentication and models](#authentication-and-models)
  - [MCP and plugins](#mcp-and-plugins)
  - [Pairing, API, and reload](#pairing-api-and-reload)
  - [Statistics, debugging, upgrade, and uninstall](#statistics-debugging-upgrade-and-uninstall)
- [Server management](#server-management)
- [Providers and model management](#providers-and-model-management)
- [Configuration examples](#configuration-examples)
- [MCP server setup](#mcp-server-setup)
- [Plugins and integrations](#plugins-and-integrations)
- [Automation and scripting](#automation-and-scripting)
- [Background execution and process management](#background-execution-and-process-management)
- [Termux and Ubuntu / Proot guide](#termux-and-ubuntu--proot-guide)
- [Common workflows](#common-workflows)
- [Troubleshooting and FAQ](#troubleshooting-and-faq)
- [Useful resources](#useful-resources)
- [Contributing](#contributing)
- [License](#license)

## What is OpenCode?

[OpenCode](https://opencode.ai/) is an open-source AI coding agent available as a terminal interface, desktop application, and web interface. It can inspect and modify a codebase, explain code, help debug problems, and run development workflows using models from supported providers.

The CLI provides an interactive terminal UI (TUI), non-interactive prompt execution, session management, provider authentication, MCP integrations, plugins, and a local or remote-capable server.

OpenCode is the agent client—not a promise of unlimited free model usage. You must connect a supported provider, use an eligible subscription, or configure a compatible model endpoint. Provider prices, quotas, rate limits, and terms are controlled by the provider.

## Key features

- Interactive terminal workflow and non-interactive `run` mode.
- Multiple model providers and model selection.
- Persistent sessions with import and export.
- Local and remote Model Context Protocol (MCP) servers.
- Plugin-based extensions and project/global configuration.
- Managed background service and standalone foreground server.
- Browser and app pairing through one-time links.
- HTTP API access and JSON output for automation.
- Native CLI builds for macOS, Windows, and Linux (x64 and ARM64); Android use is generally through a Linux userspace such as Proot.

## Installation

Use the official v2 installer or one of the currently documented package methods. Official installation options can change; consult the [OpenCode installation page](https://opencode.ai/docs/) for the current platform matrix.

### Linux and Ubuntu

**Recommended: official v2 installer**

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

Restart the shell if the installer updates `PATH`, then verify:

```bash
opencode --version
opencode --help
```

**Alternative: npm**

Install a supported Node.js/npm release, then run:

```bash
npm install -g @opencode/cli
```

**Alternative: Homebrew**

```bash
brew install anomalyco/tap/opencode-v2
```

**Arch Linux (AUR)**

```bash
paru -S opencode-beta
```

The package manager may have its own update cadence. Use the official installer when you want the current v2 channel without relying on a distribution package.

### Termux and Android

> **Platform note:** Termux runs on Android's Bionic environment, which differs from the standard Linux glibc/musl targets. Native CLI installation is not listed as an officially supported Android target. A practical community workaround is to run a supported Linux userspace (for example Ubuntu) with Proot on a compatible ARM64 Android device. This is not an official OpenCode Android CLI support guarantee.

Install Termux from a trusted source such as [F-Droid](https://f-droid.org/packages/com.termux/) or the [official Termux GitHub project](https://github.com/termux/termux-app). Then:

```bash
pkg update && pkg upgrade
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu
```

Inside the Ubuntu environment:

```bash
apt update
apt install -y curl ca-certificates git
curl -fsSL https://opencode.ai/v2/install | bash
```

If the installer reports an unsupported architecture or libc, stop and check the official platform matrix rather than forcing an unrelated binary.

**Android operational notes**

- Android may suspend or terminate background processes; do not assume a long-running job will survive battery optimization or app closure.
- `tmux` can help keep a terminal session attached within the Linux userspace, but it cannot prevent Android from killing the underlying process.
- Keep provider keys out of shared storage, screenshots, and shell history.
- Bind local servers to `127.0.0.1` unless network access is intentionally required.
- Avoid exposing a development server directly to the public internet.

### macOS

**Recommended: Homebrew v2 formula**

```bash
brew install anomalyco/tap/opencode-v2
```

**Official installer**

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

**npm**

```bash
npm install -g @opencode/cli
```

The official downloads support Apple silicon and Intel builds. Verify after installation:

```bash
opencode --version
```

### Windows

The official v2 distribution provides standalone CLI binaries for Windows x64 and ARM64. Download the matching build from the [official OpenCode downloads page](https://opencode.ai/docs/), extract it, and follow the current Windows installation instructions.

- **x64:** most Intel and AMD 64-bit PCs.
- **ARM64:** Windows on ARM devices.
- **x64 baseline:** use only when the standard x64 build is incompatible with the CPU.

The official installation page currently states that Windows package managers are not supported for the v2 CLI. Do not assume an older v1 Scoop or Chocolatey recipe installs v2.

**WSL2:** You can install the Linux build inside a WSL2 distribution by following the Linux instructions above.

### Verify installation

```bash
opencode --version
opencode --help
opencode debug paths
```

If the shell reports `opencode: command not found`, restart the terminal and check that the install directory is on `PATH`.

## First-time setup

1. Open the project you want the agent to work on:

   ```bash
   cd /path/to/your/project
   ```

2. Start the interactive TUI:

   ```bash
   opencode
   ```

3. In the TUI, run `/connect`, choose a provider, and complete its sign-in or API-key flow.
4. Run `/models` to browse and select an available model.
5. Begin with a bounded task, such as: `Explain this repository's architecture without changing files.`
6. Review proposed edits and shell commands before allowing consequential changes.

You can also manage credentials and models from the CLI:

```bash
opencode auth list
opencode auth login anthropic
opencode models
```

Replace `anthropic` with a provider ID supported by your installation. Check `opencode auth --help` and `opencode models --help` for your installed build.

**Useful first checks**

```bash
opencode --version
opencode --help
opencode auth list
opencode models
opencode session list
```

## CLI command reference

This is a practical index, not an exhaustive list of every flag. The official CLI reference documents the commands below and states that commands accept `--help` for their complete, version-specific options. Run the help command on your installed version before scripting around a flag.

### Main CLI and TUI

| Command | Purpose |
|---|---|
| `opencode` | Start the full-screen TUI in the current directory. |
| `opencode <directory>` | Open a specified project directory. |
| `opencode --help` | Show top-level help and available commands. |
| `opencode --version` | Print the installed version. |
| `opencode mini` | Start the minimal interactive interface. |
| `opencode mini --continue` | Continue the most recent session in the minimal interface. |
| `opencode mini --model <provider/model>` | Start mini with a selected model. |
| `opencode mini --prompt "..."` | Start mini with an initial prompt. |
| `opencode acp` | Start an Agent Client Protocol server over stdin/stdout for editor integrations. |

Examples:

```bash
# Open the current project
opencode

# Open another project
opencode ~/code/my-project

# Start the minimal interface
opencode mini

# Inspect available commands
opencode --help
```

### Run and serve

`run` sends a prompt and prints the response without opening the interactive interface. It is useful for scripts, CI jobs, and one-off tasks.

| Command | Purpose |
|---|---|
| `opencode run "..."` | Execute a non-interactive prompt. |
| `opencode run --model <provider/model> "..."` | Select a model for this run. |
| `opencode run --continue "..."` | Continue the last session. |
| `opencode run --session <session-id> "..."` | Continue a specific session. |
| `opencode run --file <path> "..."` | Attach a file; repeat `--file` to attach more files. |
| `opencode run --agent <agent> "..."` | Use a named agent. |
| `opencode run --format json "..."` | Emit newline-delimited JSON output. |
| `opencode run --archived "..."` | Create the run's session as archived. |
| `opencode run --auto "..."` | Auto-approve permissions that are not explicitly denied. |
| `opencode run --standalone "..."` | Use a private standalone server for this invocation. |
| `opencode serve` | Start the API and web server in the foreground. |

Examples:

```bash
opencode run "Summarize this repository and identify its main entry points."

opencode run --model <provider/model> \
  "Review src/auth.ts for correctness and security issues."

opencode run --file src/server.ts --file src/client.ts \
  "Review these files for bugs."

opencode run --continue "Now suggest regression tests for the issues you found."
```

Use a real model ID from `opencode models`; `<provider/model>` is a placeholder, not a literal model name.

### Sessions

| Command | Purpose |
|---|---|
| `opencode session list` | List sessions. |
| `opencode session list --max-count 20 --format json` | Limit the list and emit JSON. |
| `opencode session delete <session-id>` | Delete a session and its child sessions. |
| `opencode session export <session-id>` | Export session data as JSON. |
| `opencode session export <session-id> --sanitize` | Redact sensitive transcript and file data in the export. |
| `opencode session import <file-or-url>` | Import session data from a JSON file or URL. |
| `opencode session import <file> --directory <path>` | Import into a specified project directory. |

Example:

```bash
opencode session list
opencode session export <session-id> --sanitize > session.json
opencode session import session.json --directory ~/code/project
```

Session exports can contain source code, prompts, paths, and other sensitive data. Sanitization is useful but should not be treated as a guarantee that every secret has been removed.

### Authentication and models

| Command | Purpose |
|---|---|
| `opencode auth list` | List saved provider authentication entries. |
| `opencode auth list --format json` | List authentication entries as JSON. |
| `opencode auth login <provider>` | Sign in to a provider. |
| `opencode auth login <provider> --method key` | Select API-key authentication when supported. |
| `opencode auth logout <provider> <account>` | Log out a saved account. |
| `opencode auth switch <provider> <account>` | Switch the active account for an integration. |
| `opencode auth export <provider>` | Export saved provider credentials to stdout. |
| `opencode auth import <file>` | Import credentials from a file. |
| `opencode models` | List available models. |

Examples:

```bash
opencode auth login anthropic
opencode auth list
opencode models
```

**Credential warning:** `auth export` outputs secrets. Do not commit exported credentials, paste them into public issues, or store them in an unencrypted repository. Protect any exported file and delete it when it is no longer needed.

### MCP and plugins

| Command | Purpose |
|---|---|
| `opencode mcp list` | List configured MCP servers and their status. |
| `opencode mcp add <name> --url <url>` | Add a remote MCP server. |
| `opencode mcp add <name> --global -- <command> [args...]` | Add a local MCP server to global configuration. |
| `opencode mcp add <name> --env KEY=value -- <command> [args...]` | Add a local MCP server with an environment variable. |
| `opencode mcp auth <name>` | Authenticate with an OAuth-capable remote MCP server. |
| `opencode mcp logout <name>` | Remove stored OAuth credentials for an MCP server. |
| `opencode plugin list` | List configured plugins. |
| `opencode plugin list --builtin` | Include built-in server plugins in the list. |
| `opencode plugin add <package>` | Add a package plugin to global configuration. |
| `opencode plugin check` | Check package plugins for updates. |
| `opencode plugin update` | Update package plugins. |
| `opencode plugin remove <package>` | Remove a package plugin from global configuration. |

Examples:

```bash
opencode mcp list
opencode mcp add context7 --url https://mcp.context7.com/mcp

opencode plugin list
opencode plugin check
```

The package names in examples are illustrative. Install only packages and servers you trust.

### Pairing, API, and reload

| Command | Purpose |
|---|---|
| `opencode pair` | Print one-time browser/app sign-in links and a QR code. |
| `opencode pair --url https://dev.example.com` | Use an external URL in generated pairing links. |
| `opencode pair --remote` | Pair through an OpenTunnel remote address; this exposes the server to the internet. |
| `opencode pair --remote --yes` | Accept remote exposure without an interactive prompt. |
| `opencode api GET /api/session` | Make an HTTP API request to the running server. |
| `opencode api session.list --param limit=10` | Call an API operation with a query parameter. |
| `opencode api session.create --data '{"title":"New session"}'` | Send a JSON request body. |
| `opencode api GET /api/session -H "accept: application/json"` | Add a request header. |
| `opencode reload` | Reload configuration without restarting the server. |

Pairing links are single-use and expire after five minutes. Treat them like login credentials.

Examples:

```bash
opencode pair
opencode api GET /api/info
opencode api GET /api/session
opencode reload
```

### Statistics, debugging, upgrade, and uninstall

| Command | Purpose |
|---|---|
| `opencode stats` | Show shareable usage statistics. |
| `opencode stats --days 7` | Limit statistics to the last seven days. |
| `opencode stats --models` | Show model usage. |
| `opencode stats --cost` | Show cost and token details. |
| `opencode stats --json` | Print statistics as JSON. |
| `opencode stats --project .` | Show statistics for the current project. |
| `opencode debug agents` | Inspect available agents. |
| `opencode debug config` | List configuration sources. |
| `opencode debug heap-dump` | Write a heap snapshot of the running background server. |
| `opencode debug heap-dump --directory ./snapshots` | Write the heap snapshot to a chosen directory. |
| `opencode debug paths` | Show OpenCode's global paths. |
| `opencode debug paths db` | Print the database path. |
| `opencode upgrade` | Upgrade OpenCode; `update` is an alias. |
| `opencode upgrade <version> --method <method>` | Upgrade to a specific version using a selected method. |
| `opencode uninstall --dry-run` | Preview uninstall actions. |
| `opencode uninstall` | Uninstall after confirmation. |

Examples:

```bash
opencode stats --days 7 --models
opencode debug config
opencode debug paths
opencode upgrade
opencode uninstall --dry-run
```

Uninstalling removes the application/cache as documented. Session data, configuration, and state are not removed. Review the dry run before proceeding.

## Server management

OpenCode has two server modes:

- **Managed background service:** a shared per-user server managed with `opencode service`. Local CLI clients normally discover or start this service automatically.
- **Foreground server:** `opencode serve` runs the server in the foreground. This is useful for a dedicated remote host, container, or process supervisor.

### Start, inspect, restart, and stop the managed service

```bash
opencode service start
opencode service status
opencode service restart
opencode service stop
```

The service status command prints the local server address. The default port varies by platform and release channel; do not hard-code a default without checking `opencode service status`.

### Hostname, port, and CORS

Use `opencode service` to configure the managed background server:

```bash
# Inspect current settings
opencode service get hostname
opencode service get port

# Configure the listener
opencode service set hostname 127.0.0.1
opencode service set port 49374

# Allow a specific browser origin when required
opencode service set cors https://app.example.com

# Apply changed settings
opencode service start
```

Changing a service setting stops the background server; start it again to apply the new configuration.

For a standalone foreground server:

```bash
opencode serve --hostname 127.0.0.1 --port 4096
```

To allow a browser client from another origin:

```bash
opencode serve --cors https://app.example.com
```

Use an origin (scheme, host, and optional port), not a full page URL. CORS is not authentication.

### Environment variables

The server and provider environment may use different variables. The following are documented examples; consult the official docs for the full and current list.

| Variable | Use |
|---|---|
| `OPENCODE_PASSWORD` | Fixed password for a foreground `opencode serve` process and its CLI client connection. |
| `OPENTUNNEL_API` | Select a custom OpenTunnel API endpoint for remote pairing. |
| `OPENCODE_LOG_LEVEL` | Set the server log level; for the managed service, it can be passed with `opencode service set env`. |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, etc. | Provider-specific credentials, when supported by that provider. |

Example: pass a variable to the managed service process:

```bash
opencode service set env OPENCODE_LOG_LEVEL DEBUG
opencode service start
```

For a custom OpenTunnel endpoint, configure the service environment and the pairing command environment:

```bash
opencode service set env OPENTUNNEL_API https://tunnel.example.com
OPENTUNNEL_API=https://tunnel.example.com opencode pair --remote
```

Do not assume that setting an environment variable in one terminal automatically changes the environment of an already-running background service.

### Password authentication

For a foreground server, set `OPENCODE_PASSWORD`. The same variable supplies the password when a CLI client connects. HTTP clients use Basic authentication with the fixed username `opencode`.

```bash
# Terminal 1: start a protected foreground server
OPENCODE_PASSWORD='replace-with-a-long-random-secret' \
  opencode serve --hostname 127.0.0.1 --port 4096
```

```bash
# Terminal 2: connect a CLI client
OPENCODE_PASSWORD='replace-with-a-long-random-secret' \
  opencode --server http://127.0.0.1:4096
```

Test an HTTP endpoint:

```bash
curl -u 'opencode:replace-with-a-long-random-secret' \
  http://127.0.0.1:4096/api/info
```

For the managed service, use its own setting:

```bash
opencode service set password 'replace-with-a-long-random-secret'
opencode service start
```

Do not put real passwords in shell history, screenshots, public scripts, or Git. Use a secret manager or protected environment file where practical. The foreground server generates a password when `OPENCODE_PASSWORD` is not set.

### Remote access and security

> **Security warning:** `0.0.0.0` listens on all network interfaces. Other devices may be able to reach the server, and firewall/router configuration may make it reachable beyond your local network. Do not bind publicly unless you understand and have secured the exposure.

A LAN listener example (use only on a trusted, firewalled network):

```bash
OPENCODE_PASSWORD='use-a-long-unique-secret' \
  opencode serve --hostname 0.0.0.0 --port 4096
```

Safer practices:

- Prefer `127.0.0.1` and SSH port forwarding for remote administration.
- Use a VPN/private network rather than opening a raw server port to the internet.
- Set a strong password before allowing network access.
- Restrict CORS origins where browser access requires it; CORS does not replace authentication.
- Keep OpenCode, plugins, and MCP servers updated.
- Never publish API keys, passwords, pairing links, or session exports.
- Treat `opencode pair --remote` as an intentional internet exposure. Read its confirmation before accepting.

**SSH tunnel example**

On the client machine:

```bash
ssh -L 4096:127.0.0.1:4096 user@your-server
```

Then connect through the local forwarded port:

```bash
OPENCODE_PASSWORD='your-server-password' \
  opencode --server http://127.0.0.1:4096
```

### Pairing and connection

For a local browser or app sign-in, run this on the machine using the managed background service:

```bash
opencode pair
```

Open the printed one-time link in a browser or scan its QR code with a supported OpenCode app. Links work once and expire after five minutes.

For an externally reachable URL:

```bash
opencode pair --url https://dev.example.com
```

For remote pairing through OpenTunnel:

```bash
opencode pair --remote
```

The first remote pairing enables remote access only after showing a warning and asking for confirmation. `--yes` accepts that prompt non-interactively; use it only when exposure is deliberate. Pairing depends on the managed shared service and is unavailable when that service is disabled.

To connect another CLI to a running server:

```bash
opencode --server http://127.0.0.1:4096
```

## Providers and model management

OpenCode includes a provider/model catalog. Provider availability, supported authentication methods, model IDs, context limits, and pricing can change.

### Connect a provider

In the TUI:

```text
/connect
```

Choose a provider and follow its sign-in or API-key flow. Then browse models:

```text
/models
```

CLI alternatives:

```bash
opencode auth login <provider-id>
opencode auth list
opencode models
```

### Select a model for a run

```bash
opencode run --model <provider-id>/<model-id> \
  "Explain the request lifecycle in this repository."
```

Get valid IDs from `opencode models`. Model IDs copied from old tutorials may have been renamed, removed, or may not be enabled for your account.

### API keys, subscriptions, and usage

- API-key usage is generally billed by the provider according to its own pricing.
- Subscription-based sign-in may have separate plan limits and terms.
- Installing OpenCode does not grant unlimited model access.
- Rate limits, quotas, and billing are controlled by the selected provider or service.
- Keep API keys in environment variables or protected secret files rather than committing them to a repository.

For custom endpoints and model definitions, see the [official Providers guide](https://opencode.ai/docs/providers/).

## Configuration examples

OpenCode supports `opencode.json` and `opencode.jsonc`. JSONC allows comments and trailing commas. The examples below are small starting points; validate each option against the current [configuration schema](https://opencode.ai/config.json) and official [Config documentation](https://opencode.ai/docs/config/).

### Configuration locations

| Scope | Common location |
|---|---|
| Global user configuration | `~/.config/opencode/opencode.json` or `~/.config/opencode/opencode.jsonc` |
| Project configuration | `opencode.json(c)` in the project root |
| Project-local configuration directory | `.opencode/opencode.json(c)` |
| Linux system configuration | `/etc/opencode` |
| macOS system configuration | `/Library/Application Support/opencode` |
| Windows system configuration | `%ProgramData%\opencode` |

OpenCode merges configuration from applicable locations. System-managed configuration has higher precedence than user and project configuration. See the official config docs for exact merge order and managed policy behavior.

### Minimal project configuration

Create `opencode.jsonc` in your project root:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "provider/model-id",
}
```

Replace `provider/model-id` with an actual model ID returned by `opencode models`.

### Environment and file substitution

Configuration string values can reference environment variables and file contents:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "{env:OPENCODE_MODEL}",
  "providers": {
    "anthropic": {
      "settings": {
        "apiKey": "{env:ANTHROPIC_API_KEY}",
      },
    },
  },
}
```

A secret can also be read from a file:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "openai": {
      "settings": {
        "apiKey": "{file:~/.secrets/openai-key}",
      },
    },
  },
}
```

If a referenced environment variable or file is missing, the substitution resolves to an empty string. Protect secret files with restrictive permissions.

### Custom OpenAI-compatible provider

This is an illustrative provider definition. Replace the endpoint, key, and model ID with values from your gateway and confirm compatibility with its API:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "acme": {
      "name": "Acme",
      "env": ["ACME_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.example.com/v1",
      },
      "models": {
        "code-model": {
          "name": "Code Model",
        },
      },
    },
  },
}
```

Set `ACME_API_KEY` in the environment used by OpenCode. Custom provider packages and settings are provider-runtime dependent; use the official provider guide rather than assuming all gateways accept identical request formats.

## MCP server setup

The Model Context Protocol (MCP) lets OpenCode connect to external tools, resources, prompts, and instructions. MCP servers can run locally as child processes or remotely over HTTP. Every enabled server can add tools and context, so configure only the integrations you need.

### Add a remote MCP server

From the project that should use the server:

```bash
opencode mcp add context7 --url https://mcp.context7.com/mcp
opencode mcp list
```

Use `--global` to make it available across projects:

```bash
opencode mcp add context7 --global --url https://mcp.context7.com/mcp
```

Remote servers may require OAuth. If a server reports that authentication is needed, use its documented flow; for an OAuth-capable server the CLI supports:

```bash
opencode mcp auth <server-name>
```

### Add a local MCP server

A local command is passed after `--`:

```bash
opencode mcp add everything --global -- \
  npx -y @modelcontextprotocol/server-everything
```

Pass an environment variable to the process:

```bash
opencode mcp add example --env LOG_LEVEL=debug -- \
  npx -y example-mcp-server
```

The package name is illustrative. A local MCP process runs on your machine with your user's permissions. Review its source, package publisher, and requested access before installing it.

### Configure MCP manually

A local and remote server can be declared under `mcp.servers`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "local-example": {
        "type": "local",
        "command": ["npx", "-y", "example-mcp-server"],
      },
      "remote-example": {
        "type": "remote",
        "url": "https://mcp.example.com/mcp",
      },
    },
  },
}
```

For remote servers that need a secret header, keep the secret in an environment variable:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "oauth": false,
        "headers": {
          "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}",
        },
      },
    },
  },
}
```

Use the [official MCP documentation](https://opencode.ai/docs/mcp-servers/) for transport, OAuth, headers, environment, timeout, and schema details.

## Plugins and integrations

Plugins extend OpenCode with additional behavior. The CLI can list, add, check, update, and remove package plugins:

```bash
opencode plugin list
opencode plugin list --builtin
opencode plugin add <package-name>
opencode plugin check
opencode plugin update
opencode plugin remove <package-name>
```

Plugins can also be declared in configuration. The example below shows the documented package-array shape:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-example-plugin",
    {
      "package": "./plugins/local",
      "options": {
        "enabled": true,
      },
    },
  ],
}
```

Only install plugins from sources you trust. A plugin executes code as part of your OpenCode environment and may access project files, tools, or environment data available to the process. Review the plugin's permissions and source before enabling it.

See the [official Plugins guide](https://opencode.ai/docs/plugins/) for plugin loading and configuration.

## Automation and scripting

Use `opencode run` for non-interactive tasks. It exits after returning a response and is suitable for shell scripts and CI.

### Basic automation

```bash
#!/usr/bin/env bash
set -euo pipefail

cd /path/to/project
opencode run "Summarize the changes in this repository and identify likely regression risks."
```

### JSON output

`--format json` emits newline-delimited JSON suitable for downstream processing:

```bash
opencode run --format json "List the TODO comments in this repository." > opencode-output.ndjson
```

Inspect the output format from your installed version before writing a parser against it.

### Continue a previous session

```bash
opencode run --continue "Now turn the findings into a prioritized checklist."
```

### GitHub Actions example

Store provider credentials as repository or organization secrets. Do not hard-code them in workflow files.

```yaml
name: OpenCode review

on:
  pull_request:

permissions:
  contents: read
  pull-requests: read

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install OpenCode CLI
        run: npm install --global @opencode/cli

      - name: Review repository
        run: >-
          opencode run --standalone
          --model anthropic/claude-sonnet-5-5
          "Review this repository for correctness and summarize actionable issues."
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

The model in this example is illustrative; select a model available to your provider account. Restrict workflow permissions and consider whether pull-request code is trusted before running tools that can execute shell commands or modify files.

## Background execution and process management

For ordinary interactive use, OpenCode manages a shared background service for the current user. Check its status and control its lifecycle with:

```bash
opencode service status
opencode service start
opencode service restart
opencode service stop
```

For a dedicated foreground process, use `opencode serve`. A process supervisor such as `systemd`, Docker, or a container platform can manage that process. Keep passwords in a secret manager or protected environment file; do not place them in a world-readable unit file.

**Example systemd unit (Linux)**

This template assumes OpenCode is installed for a dedicated user named `opencode`, with the executable available at `/usr/local/bin/opencode`. Adjust the user, paths, working directory, and environment file to your installation.

```ini
[Unit]
Description=OpenCode API server
After=network.target

[Service]
Type=simple
User=opencode
WorkingDirectory=/srv/opencode-project
EnvironmentFile=/etc/opencode/server.env
ExecStart=/usr/local/bin/opencode serve --hostname 127.0.0.1 --port 4096
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Create `/etc/opencode/server.env` with restricted permissions:

```bash
sudo install -m 600 /dev/null /etc/opencode/server.env
sudoedit /etc/opencode/server.env
```

Add a strong `OPENCODE_PASSWORD` value to that file, then load and start the unit:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now opencode
sudo systemctl status opencode
```

This is an example deployment pattern, not an official OpenCode-managed systemd unit. Confirm the executable path with `command -v opencode` and ensure the service account can read the project and configuration it needs.

### Logs and process checks

```bash
# Check the managed service
opencode service status

# Inspect OpenCode paths
opencode debug paths

# On a systemd host, inspect the example service logs
sudo journalctl -u opencode -f
```

Do not kill processes by broad name matching unless you have confirmed which process belongs to your instance. Prefer the supported `opencode service stop` command for the managed service or your supervisor's stop command for a foreground service.

## Termux and Ubuntu / Proot guide

This section expands on the Android workaround. It is not a claim of official native Termux support.

### Install Ubuntu in Termux

```bash
pkg update && pkg upgrade
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu
```

### Install OpenCode inside Ubuntu

```bash
apt update
apt install -y curl ca-certificates git
curl -fsSL https://opencode.ai/v2/install | bash
```

If `opencode` is not found immediately after installation, start a new shell or check the installer's PATH instructions.

### Keep a terminal session alive

If `tmux` is available inside the Proot distribution:

```bash
apt install -y tmux
tmux new -s opencode
```

Start OpenCode inside tmux:

```bash
cd ~/your-project
opencode
```

Detach with `Ctrl-b`, then `d`. Reattach with:

```bash
tmux attach -t opencode
```

`tmux` preserves the terminal session while the underlying process remains alive. It does not guarantee persistence if Android kills Termux or the device shuts down.

### Proot-specific notes

- Use the Ubuntu shell for Linux commands; use `pkg` only in the outer Termux environment.
- Keep projects and secrets in the Linux home directory where possible.
- Do not assume systemd, Docker, kernel features, or hardware acceleration are available inside Proot.
- If an installer or native dependency fails, check architecture and libc compatibility instead of forcing a binary.
- Keep the OpenCode server bound to localhost unless you have a deliberate, secured network setup.

## Common workflows

### Review a repository without editing

```bash
opencode run "Explain the architecture and identify the main entry points. Do not modify files."
```

### Review selected files

```bash
opencode run --file src/auth.ts --file src/session.ts \
  "Review these files for correctness, edge cases, and security concerns."
```

### Continue an investigation

```bash
opencode run --continue "Turn the findings into a test plan."
```

### Run with a specific model

```bash
opencode run --model <provider/model> \
  "Explain the data flow through this application."
```

### Export a session safely

```bash
opencode session list
opencode session export <session-id> --sanitize > session.json
```

Treat the resulting file as sensitive even when sanitization is enabled.

### Connect to a local foreground server

On the host:

```bash
OPENCODE_PASSWORD='use-a-long-random-secret' \
  opencode serve --hostname 127.0.0.1 --port 4096
```

On a second terminal:

```bash
OPENCODE_PASSWORD='use-a-long-random-secret' \
  opencode --server http://127.0.0.1:4096
```

### Check usage

```bash
opencode stats --days 7 --models --cost
```

## Troubleshooting and FAQ

### `opencode: command not found`

- Restart the terminal after installation.
- Check the installer output for the binary directory.
- Verify that the directory is included in `PATH`.
- Run `command -v opencode` (or `where.exe opencode` in Windows PowerShell).

### The installer reports an unsupported platform

Check the official platform matrix and CPU architecture. OpenCode v2 provides native builds for macOS, Windows, and Linux on x64 and ARM64, with separate Linux glibc/musl and x64 baseline variants. Termux's native Android environment is not listed as a supported target; use a compatible Linux userspace only as a community workaround.

### Provider authentication fails

- Check the provider ID and supported authentication method.
- Run `opencode auth list`.
- Retry the provider's documented sign-in flow.
- Confirm that the API key is valid and available to the process.
- Check provider billing, quota, and network restrictions.
- Never paste credentials into public logs or issues.

### A model is missing

Run `opencode models`, reconnect the provider, and verify that the model is available to your account and region. Model catalogs and provider access change over time.

### MCP server does not connect

- Run `opencode mcp list`.
- Check the server URL, command, arguments, and environment variables.
- Confirm the local runtime (for example Node.js or Bun) is installed when required.
- Complete OAuth with `opencode mcp auth <name>` if the server requires it.
- Inspect the MCP server's own logs and documentation.

### The web UI or pairing link does not open

- Run `opencode service status` and confirm the server is running.
- Generate a fresh link with `opencode pair`; links expire after five minutes and are single-use.
- For SSH access, forward the server's local port with `ssh -L`.
- Check firewall and CORS configuration if using another origin.
- Do not expose the server publicly just to bypass a local connectivity issue.

### Password authentication fails

Ensure the same `OPENCODE_PASSWORD` is available to the foreground server and the CLI client. For the managed background service, use `opencode service set password` and restart the service. HTTP Basic authentication uses username `opencode`.

### Configuration changes are not applied

Run `opencode debug config` to inspect configuration sources. For a managed service setting, start the service again after changing it. Use `opencode reload` to reload configuration without restarting the server when appropriate.

### The server port is already in use

Check the current service address with `opencode service status`. Choose an unused port for a foreground server:

```bash
opencode serve --hostname 127.0.0.1 --port 4097
```

### Does OpenCode provide unlimited free AI usage?

No. OpenCode is an open-source coding agent. Model access, free tiers, subscription allowances, rate limits, and API costs depend on the provider or service you connect.

### Can I use OpenCode on Android?

There is no native Android/Termux target in the official CLI platform matrix. A Linux userspace such as Ubuntu under Proot may work on compatible devices, but this is a community workaround and can have limitations.

### Where can I see the exact flags for my version?

Use the command's built-in help:

```bash
opencode --help
opencode run --help
opencode serve --help
opencode service --help
```

The installed CLI's help output is the best reference for the exact version on your machine.

## Useful resources

| Resource | Link |
|---|---|
| Official OpenCode documentation | https://opencode.ai/docs/ |
| Official CLI commands | https://opencode.ai/docs/cli/commands |
| Official CLI introduction | https://opencode.ai/docs/cli/ |
| Configuration reference | https://opencode.ai/docs/config/ |
| Providers | https://opencode.ai/docs/providers/ |
| MCP servers | https://opencode.ai/docs/mcp-servers/ |
| Plugins | https://opencode.ai/docs/plugins/ |
| Official source repository | https://github.com/anomalyco/opencode |
| Official releases | https://github.com/anomalyco/opencode/releases |
| This toolkit's issues | https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/issues |

## Contributing

Contributions, corrections, and tested examples are welcome.

1. Fork the repository.
2. Create a focused branch:

   ```bash
   git checkout -b docs/improve-cli-guide
   ```

3. Make your changes and verify every command against the current official documentation or the installed CLI's `--help`.
4. Check Markdown formatting and internal links.
5. Commit with a clear message and open a pull request.

When contributing:

- Do not present unverified flags, environment variables, or configuration keys as supported.
- Label platform-specific instructions clearly.
- Never include API keys, passwords, tokens, or private session exports.
- Include the OpenCode version and platform when reporting a version-specific behavior.
- Prefer links to official documentation for fast-changing details.

For bugs and documentation requests, use the [GitHub issue tracker](https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/issues).

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) MuhammadOsamaNawab.

You may use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the conditions in the MIT License. See the `LICENSE` file for the complete license text.
