<div align="center">
# OpenCode CLI Toolkit

**A practical, community-maintained reference for installing,
configuring, operating, and automating OpenCode CLI v2.**

[![OpenCode
v2](https://img.shields.io/badge/OpenCode-v2-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](https://opencode.ai/docs/)
[![License:
MIT](https://img.shields.io/badge/License-MIT-7C3AED?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platforms-Linux%20%7C%20macOS%20%7C%20Windows%20%7C%20Termux-6D28D9?style=for-the-badge)](#installation)
[![GitHub
stars](https://img.shields.io/github/stars/MuhammadOsamaNawab/opencode-cli-toolkit?style=for-the-badge&color=8B5CF6)](https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/stargazers)
[![Last
commit](https://img.shields.io/github/last-commit/MuhammadOsamaNawab/opencode-cli-toolkit?style=for-the-badge&color=7C3AED)](https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/commits)

[Documentation](https://opencode.ai/docs/) · [Official OpenCode
source](https://github.com/anomalyco/opencode) ·
[Issues](https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/issues)
·
[Discussions](https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/discussions)
:::

------------------------------------------------------------------------

> **Version scope:** This guide targets the **OpenCode v2 CLI**.
> OpenCode is actively developed; commands, package distribution, and
> configuration can change. Check the official documentation and
> `opencode <command> --help` before applying commands to a production
> environment. This toolkit is an independent community reference and is
> not affiliated with or endorsed by the OpenCode maintainers.

## Table of contents

-   [What is OpenCode?](#what-is-opencode)
-   [Key features](#key-features)
-   [Installation](#installation)
    -   [Linux and Ubuntu](#linux-and-ubuntu)
    -   [Termux and Android](#termux-and-android)
    -   [macOS](#macos)
    -   [Windows](#windows)
-   [First-time setup](#first-time-setup)
-   [CLI command reference](#cli-command-reference)
    -   [Main CLI and TUI](#main-cli-and-tui)
    -   [Run and serve](#run-and-serve)
    -   [Sessions](#sessions)
    -   [Authentication and models](#authentication-and-models)
    -   [MCP and plugins](#mcp-and-plugins)
    -   [Pairing, API, and reload](#pairing-api-and-reload)
    -   [Statistics, debugging, upgrade, and
        uninstall](#statistics-debugging-upgrade-and-uninstall)
-   [Server management](#server-management)
-   [Providers and model management](#providers-and-model-management)
-   [Configuration examples](#configuration-examples)
-   [MCP server setup](#mcp-server-setup)
-   [Plugins and integrations](#plugins-and-integrations)
-   [Automation and scripting](#automation-and-scripting)
-   [Background execution and process
    management](#background-execution-and-process-management)
-   [Termux and Ubuntu / Proot guide](#termux-and-ubuntu--proot-guide)
-   [Common workflows](#common-workflows)
-   [Troubleshooting and FAQ](#troubleshooting-and-faq)
-   [Useful resources](#useful-resources)
-   [Contributing](#contributing)
-   [License](#license)

## What is OpenCode?

[OpenCode](https://opencode.ai/) is an open-source AI coding agent
available through a terminal interface, desktop application, and web
interface. It can inspect and modify a codebase, explain code, assist
with debugging, and run development workflows using models from
supported providers.

The CLI is the terminal entry point. It can open an interactive TUI, run
non-interactive prompts, manage sessions and credentials, expose an HTTP
server, and connect external tools through Model Context Protocol (MCP).

OpenCode does not provide model inference for free by itself. You must
connect a supported provider, use an eligible provider plan, or
configure a local/remote model service. Provider pricing, quotas, and
terms are set by the provider.

## Key features

-   Interactive terminal workflow and non-interactive `run` mode.
-   Multiple providers and model selection.
-   Persistent sessions with import and export.
-   Local and remote MCP server connections.
-   Plugin support and configuration-based extensions.
-   Background service and standalone HTTP server modes.
-   Web and app pairing using one-time links.
-   JSON output and API access for automation.
-   Linux, macOS, and Windows binaries; Android usage is generally
    through a Linux userspace such as Ubuntu in Proot.

## Installation

Use the official installer or package distribution instructions at
[opencode.ai/docs](https://opencode.ai/docs/). The commands below
reflect the v2 installation guidance available when this README was
prepared.

### Linux and Ubuntu

**Recommended: official v2 installer**

``` bash
curl -fsSL https://opencode.ai/v2/install | bash
```

Open a new shell if your PATH was updated, then verify:

``` bash
opencode --version
opencode --help
```

**Alternative: npm**

Install Node.js and npm first, then:

``` bash
npm install -g @opencode/cli
```

**Homebrew on Linux**

``` bash
brew install anomalyco/tap/opencode-v2
```

**Arch Linux (AUR)**

``` bash
paru -S opencode-beta
```

Package availability and update cadence vary. Prefer the official
installer when you need the current v2 release.

### Termux and Android

> **Compatibility note:** Termux uses Android's Bionic libc, which is
> not the same environment as the standard Linux glibc/musl builds.
> Native installation may not work reliably. The practical route is to
> run OpenCode inside an Ubuntu or Debian userspace using Proot. This is
> a community workaround, not an officially supported Android target.

1.  Install [Termux](https://termux.dev/) from a trusted distribution
    source.
2.  Update Termux packages:

``` bash
pkg update && pkg upgrade
pkg install proot-distro git
```

3.  Install and enter Ubuntu:

``` bash
proot-distro install ubuntu
proot-distro login ubuntu
```

4.  Inside Ubuntu, install prerequisites and OpenCode:

``` bash
apt update
apt install -y curl ca-certificates git
curl -fsSL https://opencode.ai/v2/install | bash
```

5.  Start a new shell if needed and verify:

``` bash
opencode --version
```

If the installer cannot find a compatible binary for the device
architecture, do not force-install an unrelated Linux binary. Check the
official download matrix and current Android support status.

**Android operational notes**

-   Keep the device awake during long jobs; Android may suspend
    background processes.
-   Use `tmux` (inside the Ubuntu environment) for resumable terminal
    sessions if available.
-   Keep API keys out of shared storage and shell history.
-   Bind servers to localhost unless you intentionally need LAN access.
-   Do not expose an unauthenticated development server to the public
    internet.

### macOS

**Homebrew (recommended v2 formula)**

``` bash
brew install anomalyco/tap/opencode-v2
```

**Official installer**

``` bash
curl -fsSL https://opencode.ai/v2/install | bash
```

**npm**

``` bash
npm install -g @opencode/cli
```

Verify:

``` bash
opencode --version
```

### Windows

The current v2 documentation provides standalone Windows CLI binaries.
Download the correct architecture from the [official OpenCode
downloads](https://opencode.ai/docs/) page and follow the included
installation instructions.

-   Windows x64: standard 64-bit Intel/AMD systems.
-   Windows ARM64: ARM-based Windows systems.
-   Use the baseline build only when the standard build is incompatible
    with the CPU.

Windows package managers are not currently listed as supported
installation methods in the official v2 CLI installation guide. Do not
assume an older v1 Scoop/Chocolatey recipe installs v2.

You can also use OpenCode in WSL2 by following the Linux instructions
inside your WSL distribution.

### Verify installation

``` bash
opencode --version
opencode --help
opencode debug paths
```

If `opencode` is not found, check that the installation directory is on
`PATH`, restart the terminal, and inspect the installer output.

## First-time setup

1.  Move into the repository you want OpenCode to work on:

``` bash
cd /path/to/your/project
```

2.  Launch the TUI:

``` bash
opencode
```

3.  In the TUI, use `/connect` to connect a provider and follow its
    authentication flow.
4.  Use `/models` to choose a model available to that provider.
5.  Start with a read-only task, for example:
    `Explain the architecture of this repository`.
6.  Review proposed changes before accepting them.

You can also manage provider credentials from the CLI:

``` bash
opencode auth list
opencode auth login <provider-id>
opencode models
```

`<provider-id>` is a placeholder. Replace it with an actual provider ID
from the current provider catalog; do not type the angle brackets.

### Useful first checks

``` bash
opencode --version
opencode --help
opencode auth list
opencode models
opencode session list
```

## CLI command reference

This section is a practical command index, not a replacement for each
command's complete flag list. The official CLI reference states that
commands accept `--help`; use that for the exact flags supported by your
installed build.

### Main CLI and TUI

  ------------------------------------------------------------------------------
  Command                                    Purpose
  ------------------------------------------ -----------------------------------
  `opencode`                                 Start the interactive terminal UI
                                             in the current project.

  `opencode --help`                          Show top-level usage and available
                                             commands.

  `opencode --version`                       Print the installed version.

  `opencode mini`                            Start the minimal interactive
                                             interface.

  `opencode mini --continue`                 Continue the last session in the
                                             minimal interface.

  `opencode mini --model <provider/model>`   Start the minimal interface with a
                                             selected model.

  `opencode mini --prompt "..."`             Provide an initial prompt to the
                                             minimal interface.

  `opencode acp`                             Start an Agent Client Protocol
                                             server over stdin/stdout for editor
                                             integrations.
  ------------------------------------------------------------------------------

Examples:

``` bash
# Open the current directory in the TUI
opencode

# Open a project explicitly
cd ~/code/my-project && opencode

# Minimal interactive UI
opencode mini

# Inspect all available top-level commands
opencode --help
```

### Run and serve

`run` sends a prompt and prints the response without opening the full
interactive interface.

  -----------------------------------------------------------------------------------
  Command                                         Purpose
  ----------------------------------------------- -----------------------------------
  `opencode run "..."`                            Execute a non-interactive prompt.

  `opencode run --model <provider/model> "..."`   Select a model for the run.

  `opencode run --continue "..."`                 Continue the last session.

  `opencode run --session <session-id> "..."`     Continue a specific session.

  `opencode run --file <path> "..."`              Attach a file to the prompt; repeat
                                                  `--file` for multiple files.

  `opencode run --agent <agent> "..."`            Run with a named agent.

  `opencode run --format json "..."`              Emit newline-delimited JSON for
                                                  scripts.

  `opencode run --archived "..."`                 Create the run's session as
                                                  archived.

  `opencode run --standalone "..."`               Use a private standalone server for
                                                  this invocation.

  `opencode serve`                                Start the HTTP API and web server
                                                  in the foreground.
  -----------------------------------------------------------------------------------

Examples:

``` bash
opencode run "Summarize the architecture and identify the main entry points."

opencode run --model openai/gpt-4.1 "Review this function for edge cases."

opencode run --file src/main.ts --file src/config.ts \
  "Review these files for correctness and security issues."

opencode run --continue "Now propose tests for the issues you found."
```

The model IDs above are examples only. Confirm availability with
`opencode models`.

### Sessions

  ------------------------------------------------------------------------------------------
  Command                                                Purpose
  ------------------------------------------------------ -----------------------------------
  `opencode session list`                                List sessions.

  `opencode session list --max-count 20 --format json`   Limit results and output JSON.

  `opencode session delete <session-id>`                 Delete a session and its child
                                                         sessions.

  `opencode session export <session-id>`                 Export session data as JSON.

  `opencode session export <session-id> --sanitize`      Export with sensitive transcript
                                                         and file data redacted.

  `opencode session import <file-or-url>`                Import session data from a JSON
                                                         file or URL.

  `opencode session import <file> --directory <path>`    Import into a specified project
                                                         directory.
  ------------------------------------------------------------------------------------------

Example:

``` bash
opencode session list
opencode session export ses_example --sanitize > session.json
opencode session import session.json --directory ~/code/project
```

Replace `ses_example` with a real session ID. Treat exported session
data as potentially sensitive even when sanitized.

### Authentication and models

  -----------------------------------------------------------------------------------
  Command                                         Purpose
  ----------------------------------------------- -----------------------------------
  `opencode auth list`                            List saved provider authentication
                                                  entries.

  `opencode auth list --format json`              List authentication entries as
                                                  JSON.

  `opencode auth login <provider>`                Authenticate with a provider.

  `opencode auth login <provider> --method key`   Select API-key authentication when
                                                  supported.

  `opencode auth logout <provider> <account>`     Remove a saved account.

  `opencode auth switch <provider> <account>`     Switch the active account for an
                                                  integration.

  `opencode auth export <provider>`               Export provider credentials to
                                                  stdout.

  `opencode auth import <file>`                   Import credentials from a file.

  `opencode models`                               List available models.
  -----------------------------------------------------------------------------------

**Credential warning:** `auth export` produces secrets. Never commit
exported credentials, paste them into public issues, or store them in an
unencrypted repository.

Example:

``` bash
opencode auth login anthropic
opencode auth list
opencode models
```

### MCP and plugins

  -----------------------------------------------------------------------------------------------
  Command                                                     Purpose
  ----------------------------------------------------------- -----------------------------------
  `opencode mcp list`                                         List configured MCP servers and
                                                              connection status.

  `opencode mcp add <name> --url <url>`                       Add a remote MCP server.

  `opencode mcp add <name> --global -- <command> [args...]`   Add a local MCP server to global
                                                              configuration.

  `opencode mcp auth <name>`                                  Authenticate with an OAuth-capable
                                                              MCP server.

  `opencode mcp logout <name>`                                Remove stored OAuth credentials for
                                                              a server.

  `opencode plugin list`                                      List configured plugins.

  `opencode plugin list --builtin`                            Include built-in server plugins.

  `opencode plugin add <package>`                             Add a package plugin to global
                                                              configuration.

  `opencode plugin check`                                     Check package plugins for updates.

  `opencode plugin update`                                    Update package plugins.

  `opencode plugin remove <package>`                          Remove a package plugin from global
                                                              configuration.
  -----------------------------------------------------------------------------------------------

Examples:

``` bash
opencode mcp list
opencode mcp add context7 --url https://mcp.context7.com/mcp

opencode plugin list
opencode plugin add @example/opencode-plugin
```

The package name is illustrative; install only plugins you trust.

### Pairing, API, and reload

  -------------------------------------------------------------------------------------
  Command                                           Purpose
  ------------------------------------------------- -----------------------------------
  `opencode pair`                                   Generate one-time links and a QR
                                                    code to sign a browser or app into
                                                    the server.

  `opencode pair --url <url>`                       Use an external URL in generated
                                                    pairing links.

  `opencode pair --remote`                          Pair through an OpenTunnel remote
                                                    address; this exposes the server to
                                                    the internet.

  `opencode pair --remote --yes`                    Accept remote pairing without an
                                                    interactive confirmation.

  `opencode api GET /api/session`                   Make an HTTP API request to the
                                                    running server.

  `opencode api <operation-id> --param key=value`   Call an API operation with a query
                                                    parameter.

  `opencode api <operation-id> --data '<json>'`     Send a JSON request body.

  `opencode reload`                                 Reload configuration without
                                                    restarting the server.
  -------------------------------------------------------------------------------------

Examples:

``` bash
opencode api GET /api/info
opencode api GET /api/session
opencode reload
opencode pair
```

Pairing links are one-time and expire after five minutes. Treat them
like login credentials.

### Statistics, debugging, upgrade, and uninstall

  ------------------------------------------------------------------------------------
  Command                                          Purpose
  ------------------------------------------------ -----------------------------------
  `opencode stats`                                 Show shareable usage statistics.

  `opencode stats --days 7`                        Limit statistics to the last seven
                                                   days.

  `opencode stats --models`                        Show model usage.

  `opencode stats --cost`                          Show cost and token details.

  `opencode stats --json`                          Print statistics as JSON.

  `opencode stats --project .`                     Limit statistics to the current
                                                   project.

  `opencode debug agents`                          Inspect available agents.

  `opencode debug config`                          List configuration sources.

  `opencode debug heap-dump`                       Write a heap snapshot of the
                                                   running background server.

  `opencode debug paths`                           Show OpenCode's global paths.

  `opencode debug paths db`                        Print the database path.

  `opencode upgrade`                               Upgrade OpenCode.

  `opencode upgrade <version> --method <method>`   Upgrade to a version using a
                                                   specified package manager.

  `opencode uninstall --dry-run`                   Preview uninstall actions.

  `opencode uninstall`                             Uninstall OpenCode after
                                                   confirmation.
  ------------------------------------------------------------------------------------

Examples:

``` bash
opencode stats --days 7 --models
opencode debug config
opencode debug paths
opencode upgrade
opencode uninstall --dry-run
```

Uninstalling removes the application/cache as documented, but does not
remove session data, configuration, or state. Review the dry run first.

## Server management

OpenCode has two related server workflows:

-   **Managed background service:** controlled by `opencode service`;
    useful for the local shared server used by clients.
-   **Foreground server:** started with `opencode serve`; useful for a
    dedicated process, remote host, container, or process supervisor.

### Start, inspect, restart, and stop the managed service

``` bash
opencode service start
opencode service status
opencode service restart
opencode service stop
```

OpenCode normally discovers or starts the shared service automatically.
These commands are useful for lifecycle management and troubleshooting.

### Hostname and port

Configure the managed service:

``` bash
# Inspect current settings
opencode service get hostname
opencode service get port

# Change settings
opencode service set hostname 127.0.0.1
opencode service set port 4096

# Apply settings by starting the service again
opencode service start
```

To run a foreground server on a specific address and port:

``` bash
opencode serve --hostname 127.0.0.1 --port 4096
```

The documented server options also include CORS configuration:

``` bash
opencode serve --cors https://app.example.com
```

Use the exact origin (scheme, host, and optional port) rather than a
full page URL.

### Environment variables and service environment

For a foreground server, the documented password variable is
`OPENCODE_PASSWORD`:

``` bash
OPENCODE_PASSWORD='replace-with-a-long-random-secret' \
  opencode serve --hostname 127.0.0.1 --port 4096
```

The managed service can receive environment variables through its
service settings:

``` bash
opencode service set env OPENCODE_LOG_LEVEL DEBUG
```

OpenCode also supports configuration variables such as
`OPENCODE_CONFIG`, `OPENCODE_CONFIG_DIR`, and other runtime options.
Consult the [official environment-variable
reference](https://opencode.ai/docs/) for the current full list; do not
assume every environment variable affects both the client and a
separately running service.

### Password authentication

A foreground server uses `OPENCODE_PASSWORD`. When set, the server uses
that password instead of generating one. For HTTP Basic authentication,
the username is `opencode`.

``` bash
# Terminal 1: start server
OPENCODE_PASSWORD='use-a-long-unique-secret' \
  opencode serve --hostname 127.0.0.1 --port 4096

# Terminal 2: connect a CLI client
OPENCODE_PASSWORD='use-a-long-unique-secret' \
  opencode --server http://127.0.0.1:4096

# Test the API with Basic authentication
curl -u 'opencode:use-a-long-unique-secret' \
  http://127.0.0.1:4096/api/info
```

Do not put real passwords in shell history, screenshots, scripts
committed to Git, or public documentation. Prefer a secret manager or
protected environment file.

The managed service password can be set separately:

``` bash
opencode service set password 'use-a-long-unique-secret'
opencode service start
```

### Remote access and security

> **Security warning:** Binding to `0.0.0.0` makes the server listen on
> all network interfaces. This can make it reachable from other devices
> and, depending on firewall/router configuration, potentially from
> outside your network. Do not use it casually.

For a LAN-only setup, use a firewall and a strong password:

``` bash
OPENCODE_PASSWORD='use-a-long-random-secret' \
  opencode serve --hostname 0.0.0.0 --port 4096
```

Safer alternatives include:

-   Keep the server on `127.0.0.1` and use SSH port forwarding.
-   Use a VPN/private network rather than exposing a raw port.
-   Allow only known CORS origins; CORS is not authentication.
-   Keep OpenCode and plugins updated.
-   Never share pairing URLs, passwords, or API credentials.
-   Avoid forwarding the server through an unrestricted public tunnel.

**SSH tunnel example**

On your client machine:

``` bash
ssh -L 4096:127.0.0.1:4096 user@your-server
```

Then connect locally:

``` bash
opencode --server http://127.0.0.1:4096
```

### Pairing and connection

On the machine running the server:

``` bash
opencode pair
```

Open the generated one-time URL in a browser or scan the QR code from a
supported app. The link expires after five minutes and works once.

For an explicitly configured public URL:

``` bash
opencode pair --url https://dev.example.com
```

Remote OpenTunnel pairing:

``` bash
opencode pair --remote
```

> `--remote` exposes the server through a remote address. Read the
> confirmation and security implications before accepting. Do not use
> `--yes` to bypass a security prompt unless the exposure is intentional
> and controlled.

Connect another CLI to a server:

``` bash
opencode --server http://127.0.0.1:4096
```

## Providers and model management

OpenCode supports a provider catalog and custom provider definitions.
Provider availability, authentication methods, model IDs, and pricing
can change.

### Connect a provider

Inside the TUI:

``` text
/connect
```

Choose the provider and complete its sign-in or API-key flow. Then
list/select models:

``` text
/models
```

CLI alternatives:

``` bash
opencode auth login <provider-id>
opencode auth list
opencode models
```

### Choose a model

Model IDs use the provider/model form, for example:

``` bash
opencode run --model <provider-id>/<model-id> "Explain this project"
```

Get valid IDs from:

``` bash
opencode models
```

Do not copy a model name from an old tutorial without checking that it
is still available to your account.

### API keys and usage

-   Provider API keys are usually billed by the provider according to
    its own rates.
-   A subscription-based login may have separate terms and usage limits.
-   A working OpenCode installation does not guarantee unlimited model
    access.
-   Usage caps, rate limits, and billing are controlled by the selected
    provider.

For custom provider configuration, see the [official Providers
guide](https://opencode.ai/docs/providers/).

## Configuration examples

OpenCode supports `opencode.json` and `opencode.jsonc`. JSONC permits
comments and trailing commas. The examples below are deliberately small;
add only settings supported by the current schema.

### Project configuration

Create `opencode.jsonc` in the project root:

``` jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "provider/model-id"
}
```

Replace `provider/model-id` with a real model ID from `opencode models`.

### Environment variable substitution

OpenCode configuration supports `{env:NAME}` substitutions inside JSON
strings:

``` jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "{env:OPENCODE_MODEL}"
}
```

If the variable is not set, it resolves to an empty string.

### Read a secret from a file

``` jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "openai": {
      "settings": {
        "apiKey": "{file:~/.secrets/openai-key}"
      }
    }
  }
}
```

Protect the secret file:

``` bash
mkdir -p ~/.secrets
chmod 700 ~/.secrets
chmod 600 ~/.secrets/openai-key
```

Provider configuration fields can differ by provider/runtime. Use the
provider documentation and configuration schema rather than assuming
every provider uses the same key names.

### Custom OpenAI-compatible provider (illustrative)

``` jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "acme": {
      "name": "Acme",
      "env": ["ACME_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.example.com/v1"
      },
      "models": {
        "code-model": {
          "name": "Code Model"
        }
      }
    }
  }
}
```

Set `ACME_API_KEY` in the environment used by OpenCode. Replace the
example endpoint, provider name, and model ID with values supplied by
your gateway. Confirm compatibility with the provider before using this
template.

## MCP server setup

MCP (Model Context Protocol) lets OpenCode connect to external tools,
resources, and prompts. MCP servers can be local processes or remote
services. Each connected tool can consume model context, so enable only
what you need.

### Add a remote MCP server

``` bash
opencode mcp add context7 --url https://mcp.context7.com/mcp
opencode mcp list
```

For global configuration:

``` bash
opencode mcp add context7 --global --url https://mcp.context7.com/mcp
```

Remote servers may require OAuth or other authentication. Follow the
provider's authentication instructions and inspect the connection state
with `opencode mcp list`.

### Add a local MCP server

The CLI supports a local command after `--`:

``` bash
opencode mcp add everything --global -- \
  npx -y @modelcontextprotocol/server-everything
```

For a server requiring an environment variable:

``` bash
opencode mcp add example --env LOG_LEVEL=debug -- \
  npx -y example-mcp-server
```

Use only packages from sources you trust. A local MCP server runs code
on your machine with the permissions of your user account.

### Configure MCP manually

In v2, server definitions belong under `mcp.servers`:

``` jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "local-example": {
        "type": "local",
        "command": ["npx", "-y", "example-mcp-server"]
      },
      "remote-example": {
        "type": "remote",
        "url": "https://mcp.example.com/mcp"
      }
    }
  }
}
```

This is a structural example. Add the environment, headers, OAuth, and
other fields required by the server's own documentation. Use
`{env:VARIABLE_NAME}` for environment substitution in configuration
strings.

### MCP management

``` bash
opencode mcp list
opencode mcp auth <server-name>
opencode mcp logout <server-name>
```

In the TUI, `/mcps` opens MCP server management for authentication and
status.

## Plugins and integrations

Plugins extend OpenCode behavior. They can be installed as packages or
loaded from local plugin directories. A plugin executes code in the
OpenCode environment; review its source and dependencies before enabling
it.

### Manage plugins

``` bash
opencode plugin list
opencode plugin list --builtin
opencode plugin add <package-name>
opencode plugin check
opencode plugin update
opencode plugin remove <package-name>
```

### Configure a package plugin

``` jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "example-opencode-plugin",
    "@acme/opencode-plugin"
  ]
}
```

Pin a version when reproducibility matters:

``` jsonc
{
  "plugins": ["example-opencode-plugin@1.2.0"]
}
```

### Local plugin directory

OpenCode can discover plugin files and package directories in
`.opencode/plugins/`:

``` text
project/
└── .opencode/
    └── plugins/
        ├── reviewer.ts
        └── formatter.js
```

Global plugin directories can be placed under the OpenCode config
directory, commonly `~/.config/opencode/plugins/` on Linux. See the
official plugin documentation for platform-specific paths and discovery
rules.

## Automation and scripting

Non-interactive `run` mode is suitable for shell scripts, CI jobs, and
repeatable tasks. Use API keys stored in your CI secret manager. Avoid
embedding credentials in source files.

### Basic shell automation

``` bash
#!/usr/bin/env bash
set -euo pipefail

opencode run --format json \
  "Review the staged changes and report correctness risks."
```

The `--format json` option emits newline-delimited JSON. Parse the
actual output schema produced by your installed version; do not assume
it is a single JSON document.

### Attach files to a scripted review

``` bash
opencode run \
  --file src/auth.ts \
  --file src/session.ts \
  "Review these files for security and correctness issues."
```

### Continue the previous session

``` bash
opencode run --continue "Add tests for the problems you identified."
```

### GitHub Actions example

Store `ANTHROPIC_API_KEY` as a repository or organization secret before
using this workflow. Replace the model ID with one available to your
provider account.

``` yaml
name: OpenCode review

on:
  pull_request:

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install OpenCode v2
        run: npm install --global @opencode/cli

      - name: Review repository
        run: >
          opencode run --standalone
          --model anthropic/your-available-model
          "Review this repository for correctness and summarize issues."
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

Treat model output as advisory. Require human review before merging or
deploying generated changes.

### API request from a script

``` bash
opencode api GET /api/info
opencode api GET /api/session
```

The API command uses OpenCode's local service discovery/authentication
flow. See the official API reference for available paths and operation
IDs.

## Background execution and process management

### Managed service (recommended for shared local use)

``` bash
opencode service start
opencode service status
```

Stop it when you no longer need it:

``` bash
opencode service stop
```

### Foreground process in a terminal

``` bash
opencode serve --hostname 127.0.0.1 --port 4096
```

This process stays attached to the terminal. Stop it with `Ctrl+C`.

### Use tmux on Linux / Proot

If `tmux` is installed:

``` bash
tmux new -s opencode
opencode serve --hostname 127.0.0.1 --port 4096
```

Detach with `Ctrl+B`, then `D`. Reattach:

``` bash
tmux attach -t opencode
```

Stop the foreground server with `Ctrl+C` inside the session, then exit
tmux.

### Process inspection

On Linux, standard process tools can help locate a foreground process:

``` bash
ps -ef | grep '[o]pencode'
```

Avoid killing processes by broad name patterns on shared systems. Prefer
`opencode service stop` for the managed service or `Ctrl+C` for a
foreground server.

## Termux and Ubuntu / Proot guide

This is an unofficial environment guide. Termux is Android-native; Proot
provides a Linux userspace but is not a full virtual machine and does
not turn Android into a standard Linux host.

### Recommended layout

``` text
Android
└── Termux
    └── Proot-Distro
        └── Ubuntu
            ├── OpenCode v2 CLI
            ├── Git
            └── Project workspace
```

### Install and launch

In Termux:

``` bash
pkg update && pkg upgrade
pkg install proot-distro git
proot-distro install ubuntu
proot-distro login ubuntu
```

Inside Ubuntu:

``` bash
apt update
apt install -y curl ca-certificates git tmux
curl -fsSL https://opencode.ai/v2/install | bash
opencode --version
```

If `opencode` is not found, start a fresh shell and check
`echo "$PATH"`. Follow the installer output for the actual binary
location.

### Access Android files

Termux storage access can be enabled with:

``` bash
termux-setup-storage
```

The shared storage mount path from inside Proot can vary with the
Proot-Distro setup. Check the paths available in your environment rather
than assuming a fixed mount. Avoid placing private keys in shared
Android storage.

### Run a persistent session

``` bash
tmux new -s coding
cd ~/project
opencode
```

Detach with `Ctrl+B`, then `D`; return with:

``` bash
tmux attach -t coding
```

Android may terminate background work to save power. A tmux session does
not prevent the operating system from killing Termux. Keep the app
exempt from battery optimization where appropriate, and save work
frequently.

### Proot networking

A server bound to `127.0.0.1` is generally the safest starting point.
Access from another device may require Android/Proot networking
configuration and firewall changes. Do not switch to `0.0.0.0` unless
you understand which interfaces can reach the process and have
configured authentication.

## Common workflows

### Start OpenCode in an existing repository

``` bash
cd ~/code/my-app
opencode
```

### Ask for a repository overview without opening the TUI

``` bash
opencode run "Explain the architecture, main modules, and test commands."
```

### Review selected files

``` bash
opencode run \
  --file package.json \
  --file src/index.ts \
  "Identify dependency and runtime risks."
```

### Continue a task

``` bash
opencode run --continue "Implement the next step and explain the changes."
```

### Check model availability

``` bash
opencode models
```

### Inspect sessions and export one

``` bash
opencode session list
opencode session export <session-id> --sanitize > review-session.json
```

### Start a local server and connect another client

Terminal 1:

``` bash
OPENCODE_PASSWORD='long-random-secret' \
  opencode serve --hostname 127.0.0.1 --port 4096
```

Terminal 2:

``` bash
OPENCODE_PASSWORD='long-random-secret' \
  opencode --server http://127.0.0.1:4096
```

### Diagnose a service

``` bash
opencode service status
opencode api GET /api/info
opencode debug config
opencode debug paths
```

## Troubleshooting and FAQ

### `opencode: command not found`

-   Restart the terminal after installation.
-   Check `echo "$PATH"`.
-   Re-run the official installer or inspect its output.
-   In Proot, install OpenCode inside the Ubuntu environment, not only
    in Termux.

### The CLI installs but does not start on Android

Termux's native runtime differs from standard Linux builds. Use
Ubuntu/Debian in Proot and install from inside that environment. If no
compatible binary is available for the device architecture, check
official support rather than forcing an incompatible build.

### No models are listed

-   Run `opencode auth list`.
-   Connect a provider with `/connect` or
    `opencode auth login <provider>`.
-   Run `opencode models` again.
-   Confirm the provider account has access to models and that its
    credentials are valid.

### Authentication or API key errors

-   Check the provider's credential and account status.
-   Ensure the key is supplied to the process that makes the request.
-   Avoid spaces/newlines accidentally copied into environment values.
-   Never publish keys in logs, issue reports, or config files committed
    to Git.

### Server is not reachable

``` bash
opencode service status
opencode api GET /api/info
```

For a foreground server, confirm its process is running and that the
client uses the correct hostname and port. A server bound to `127.0.0.1`
is not reachable directly from another machine.

### Browser reports a CORS error

Add the exact browser origin to the server's CORS configuration. CORS
does not provide authentication and does not make an exposed server
safe.

### Configuration changes do not take effect

Try:

``` bash
opencode reload
```

For managed service settings, changing a setting stops the background
service; start it again:

``` bash
opencode service start
```

### How do I see the actual supported flags?

Use the installed CLI's help output:

``` bash
opencode --help
opencode run --help
opencode serve --help
opencode service --help
opencode auth --help
```

The installed binary is the final authority for its exact build.

### Does OpenCode include free unlimited AI?

No. OpenCode is the client/agent. Model access is subject to the
selected provider's plan, API pricing, quotas, and rate limits. A free
provider tier may have limits and can change.

### Can I use OpenCode remotely?

Yes. Use SSH forwarding, a private network, or the documented
pairing/remote access flow. Protect the server with a strong password
and understand the exposure before binding to all interfaces or enabling
a public tunnel.

### Is this repository the official OpenCode project?

No. This repository is an independent reference toolkit. The official
project is maintained at
[anomalyco/opencode](https://github.com/anomalyco/opencode).

## Useful resources

  ----------------------------------------------------------------------------------------------------------------
  Resource                                                                     Description
  ---------------------------------------------------------------------------- -----------------------------------
  [OpenCode documentation](https://opencode.ai/docs/)                          Official product and CLI
                                                                               documentation.

  [CLI command reference](https://opencode.ai/docs/cli/commands/)              Current commands and examples.

  [CLI introduction](https://opencode.ai/docs/cli/)                            Installation and CLI overview.

  [Configuration](https://opencode.ai/docs/config/)                            Config files, schema, paths, and
                                                                               variables.

  [Providers](https://opencode.ai/docs/providers/)                             Provider authentication and model
                                                                               configuration.

  [MCP servers](https://opencode.ai/docs/mcp-servers/)                         Local and remote MCP setup.

  [Plugins](https://opencode.ai/docs/plugins/)                                 Plugin configuration and lifecycle.

  [Web interface and pairing](https://opencode.ai/docs/cli/web/)               Server, pairing, and remote
                                                                               connection details.

  [Official GitHub repository](https://github.com/anomalyco/opencode)          Source code, releases, and official
                                                                               issue tracker.

  [This toolkit's                                                              Report documentation errors and
  issues](https://github.com/MuhammadOsamaNawab/opencode-cli-toolkit/issues)   request additions.
  ----------------------------------------------------------------------------------------------------------------

## Contributing

Contributions are welcome. Help keep this reference accurate as OpenCode
evolves.

1.  Fork the repository.
2.  Create a focused branch:

``` bash
git checkout -b docs/update-cli-reference
```

3.  Make the change and verify every command against the current
    official docs or the installed CLI.
4.  Check Markdown formatting and internal links.
5.  Commit with a clear message:

``` bash
git add README.md
git commit -m "docs: update OpenCode v2 reference"
```

6.  Push your branch and open a pull request.

### Contribution guidelines

-   Target OpenCode v2 unless a section is explicitly labeled otherwise.
-   Never present unverified commands, flags, environment variables, or
    configuration keys as supported.
-   Link to official sources for version-sensitive instructions.
-   Label platform-specific workarounds, especially Termux/Proot.
-   Include security warnings for network exposure, credentials, and
    third-party plugins.
-   Keep examples copyable and use placeholders for secrets.
-   Do not commit API keys, passwords, session exports, or private
    project data.

For significant changes, include the OpenCode version and platform used
to verify the instructions.

## License

This project is licensed under the **MIT License**. See the
[`LICENSE`](LICENSE) file for the complete license text.

Copyright (c) MuhammadOsamaNawab.

------------------------------------------------------------------------

::: {align="center"}
**Maintained by
[MuhammadOsamaNawab](https://github.com/MuhammadOsamaNawab)**

If this reference saves you time, consider starring the repository.

[Back to top](#opencode-cli-toolkit)
</div>
