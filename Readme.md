<div align="center">⚡ OpenCode CLI Toolkit

The practical reference for OpenCode developers

A community-maintained collection of commands, configuration examples, server workflows, authentication guides, automation scripts, and troubleshooting notes for OpenCode CLI.

<br/>"OpenCode" (https://img.shields.io/badge/OpenCode-CLI-7C3AED?style=for-the-badge)
"Documentation" (https://img.shields.io/badge/Docs-Community%20Reference-18181B?style=for-the-badge)
"License" (https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)

Explore · Configure · Automate · Troubleshoot

"Documentation" (#-documentation) · "Quick Start" (#-quick-start) · "Commands" (#-cli-command-reference) · "Contributing" (#-contributing)

</div>---

📌 Overview

OpenCode CLI Toolkit is an independent community reference for working with OpenCode from the terminal.

This repository brings useful OpenCode documentation and practical workflows together in one place, covering:

- CLI commands and options
- Installation and environment setup
- AI providers, authentication, and models
- Interactive terminal usage
- Server hosting and remote access
- Sessions and conversation management
- MCP servers and plugins
- Configuration and customization
- Linux, Ubuntu, and Termux workflows
- Automation and process management
- Troubleshooting and security practices

«Note: This is an independent community project. It is not affiliated with or maintained by the official OpenCode team.»

📚 Documentation

Section| Description
Installation| Install and verify OpenCode
CLI Reference| Commands, options, and examples
Interactive TUI| Work with OpenCode in the terminal
AI Providers| Configure provider credentials
Models| Discover and select AI models
Sessions| Manage and transfer sessions
Server| Run OpenCode as a server
Remote Access| Connect clients to a remote server
Authentication| Manage credentials and access
MCP| Configure Model Context Protocol servers
Plugins| Install and manage plugins
Configuration| Customize OpenCode behavior
Termux & Ubuntu| Mobile and Linux workflows
Automation| Scripts and background processes
Troubleshooting| Common errors and solutions

🚀 Quick Start

1. Verify installation

opencode --version

2. View available commands

opencode --help

3. Start OpenCode

opencode

4. Open a project directory

cd /path/to/project
opencode .

5. Run a one-time prompt

opencode run "Explain the structure of this project"

📦 Installation

Use the official installation instructions for your operating system.

Linux / macOS / WSL

curl -fsSL https://opencode.ai/install | bash

Verify the installation:

opencode --version

Official installation guide: https://opencode.ai/docs/

⌨️ CLI Command Reference

The following commands are useful starting points. Exact options and availability can vary between OpenCode releases.

General commands

Command| Purpose
"opencode"| Launch interactive terminal UI
"opencode ."| Open current project
"opencode --help"| Display CLI help
"opencode --version"| Display installed version
"opencode run "prompt""| Execute a one-time prompt
"opencode models"| List available models
"opencode serve"| Start the server
"opencode auth"| Manage provider credentials
"opencode session"| Manage sessions
"opencode mcp"| Manage MCP servers
"opencode plugin"| Manage plugins

Help commands

Use the built-in help to inspect individual commands:

opencode serve --help
opencode run --help
opencode auth --help
opencode session --help
opencode mcp --help
opencode plugin --help

Run with a specific model

opencode run --model provider/model "Your prompt"

Replace "provider/model" with a model identifier shown by:

opencode models

🖥️ Interactive Terminal UI

Start the terminal interface:

opencode

Open a particular project:

opencode /path/to/project

Continue the previous session:

opencode --continue

Inspect available startup options:

opencode --help

🌐 Server Management

OpenCode can run as a server, allowing supported clients to connect to its backend.

Start a server

opencode serve

Listen on a specific address and port

opencode serve --hostname 0.0.0.0 --port 4096

Common server options

Option| Purpose
"--hostname"| Set the listening hostname
"--port"| Set the listening port
"--cors"| Configure allowed browser origins
"--service"| Enable service mode
"--stdio"| Use standard input/output transport

Check the options supported by your installed version:

opencode serve --help

Connect a client

Where supported, a client can connect to the server's address:

http://SERVER_IP:4096

Do not expose a server publicly without configuring authentication and network security.

🔐 Authentication & AI Providers

OpenCode supports authentication with configured AI providers.

Login

opencode auth login

List authenticated providers

opencode auth list

Logout

opencode auth logout

Inspect authentication options

opencode auth --help

Security: Never publish API keys, access tokens, credential exports, or private configuration files.

🤖 Models

List available models:

opencode models

Use a model with a one-time prompt:

opencode run --model provider/model "Write a Python script"

The actual model identifier depends on the provider and your configured credentials.

💬 Session Management

OpenCode provides commands for managing saved sessions.

opencode session --help

Examples:

opencode session list

opencode session export SESSION_ID

opencode session import session.json

Exporting session data may include private conversation content and project information. Review exported files before sharing them.

🔌 MCP Servers

Model Context Protocol (MCP) allows OpenCode to connect to external tools and services.

List configured servers:

opencode mcp list

Add a remote MCP server:

opencode mcp add context7 --url https://mcp.context7.com/mcp

Inspect MCP commands:

opencode mcp --help

Only connect to MCP servers you trust.

🧩 Plugins

List installed plugins:

opencode plugin list

Inspect plugin commands:

opencode plugin --help

The plugin interface and compatibility requirements may differ between major OpenCode versions.

⚙️ Configuration

OpenCode supports configuration files for customizing providers, models, tools, agents, plugins, and other behavior.

Common locations include:

Project configuration:
./opencode.json

User configuration:
~/.config/opencode/

Authentication data:
~/.local/share/opencode/

Configuration locations and supported fields can change. Consult the official configuration documentation before modifying files.

📱 Termux & Ubuntu Workflows

OpenCode can be used in Linux environments running through Termux, including Ubuntu installed with "proot-distro".

Enter Ubuntu

proot-distro login ubuntu

Verify OpenCode inside Ubuntu

which opencode
opencode --version

Start OpenCode

opencode

Start the server

opencode serve --hostname 0.0.0.0 --port 4096

Important: Commands installed inside Ubuntu may not be directly available in the Termux environment. Run them inside the correct environment.

🔄 Background Process Management

For Linux environments, GNU Screen can keep a terminal process running after you detach.

Start a named session:

screen -S opencode

Run OpenCode inside it:

opencode serve --hostname 0.0.0.0 --port 4096

Detach:

Ctrl + A, then D

List sessions:

screen -ls

Reattach:

screen -r opencode

Screen is an external terminal utility, not an OpenCode command.

🛠️ Troubleshooting

Problem| Suggested check
"opencode: command not found"| Check installation and PATH
Wrong version| Run "opencode --version"
Server unavailable| Check hostname, port, and process
Authentication failure| Inspect provider credentials
Model unavailable| Run "opencode models"
MCP connection failure| Inspect server configuration and logs
Plugin error| Check plugin compatibility
Termux cannot find OpenCode| Verify the Ubuntu environment

Useful diagnostic commands

which opencode
opencode --version
opencode --help
opencode serve --help

🔒 Security Checklist

- Never commit API keys or passwords.
- Do not publish authentication exports.
- Use strong server authentication.
- Avoid exposing server ports directly to the internet.
- Restrict access to trusted clients.
- Review third-party plugins and MCP servers.
- Keep OpenCode and its dependencies updated.

📖 Official Resources

- "OpenCode Website" (https://opencode.ai/)
- "Official Documentation" (https://opencode.ai/docs/)
- "CLI Commands" (https://opencode.ai/docs/cli/commands)
- "Configuration" (https://opencode.ai/docs/config/)
- "Official GitHub Repository" (https://github.com/anomalyco/opencode)

🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Add or improve documentation.
4. Verify commands against the relevant OpenCode version.
5. Submit a pull request.

Please include the OpenCode version and operating system when reporting command-related issues.

📄 License

This project is licensed under the MIT License.

See the "LICENSE" (LICENSE) file for details.

---

<div align="center">OpenCode CLI Toolkit

One place for practical OpenCode knowledge.

Made for developers and the OpenCode community.

</div>
