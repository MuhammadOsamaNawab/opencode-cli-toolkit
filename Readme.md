⚡ OpenCode CLI Toolkit

A practical command reference and documentation hub for OpenCode CLI.

""OpenCode" (https://img.shields.io/badge/OpenCode-CLI-8B5CF6?style=for-the-badge)" (https://opencode.ai/)
""Documentation" (https://img.shields.io/badge/Documentation-Community-blue?style=for-the-badge)" (https://opencode.ai/docs/)
""License" (https://img.shields.io/badge/License-MIT-green?style=for-the-badge)" (LICENSE)

Explore, configure, automate, and manage OpenCode from your terminal.

---

📖 Table of Contents

1. "Overview" (#-overview)
2. "Installation" (#-installation)
3. "Quick Start" (#-quick-start)
4. "CLI Command Reference" (#-cli-command-reference)
5. "Server Management" (#-server-management)
6. "Models" (#-models)
7. "Authentication" (#-authentication)
8. "Sessions" (#-sessions)
9. "MCP and Plugins" (#-mcp-and-plugins)
10. "Configuration" (#-configuration)
11. "Termux and Ubuntu" (#-termux-and-ubuntu)
12. "Troubleshooting" (#-troubleshooting)
13. "Security" (#-security)
14. "Official Resources" (#-official-resources)

📌 Overview

OpenCode CLI Toolkit is an independent community-maintained reference for developers who use OpenCode.

This repository brings useful commands, examples, configuration guidance, and practical workflows together.

What's covered:

- CLI commands and options
- Installation and setup
- AI providers and authentication
- Model selection
- Server hosting and remote access
- Session management
- MCP servers and plugins
- Configuration
- Linux, Ubuntu, and Termux
- Automation and troubleshooting

«This is an independent community project and is not affiliated with the official OpenCode team.»

📥 Installation

Install OpenCode using the official installer:

curl -fsSL https://opencode.ai/install | bash

Verify the installation:

opencode --version

Display available commands:

opencode --help

🚀 Quick Start

Start OpenCode:

opencode

Open the current directory as a project:

opencode .

Run a one-time prompt:

opencode run "Explain this project"

Check available models:

opencode models

⌨️ CLI Command Reference

The following table explains the main OpenCode CLI commands.

General Commands

Command| Description
"opencode"| Start the interactive terminal interface.
"opencode ."| Open the current directory as a project.
"opencode /path/to/project"| Open a specified project directory.
"opencode --help"| Display command-line help.
"opencode --version"| Display the installed version.
"opencode run "prompt""| Execute a prompt without starting the interactive interface.
"opencode models"| Display available AI models.
"opencode serve"| Start the OpenCode server.
"opencode auth"| Access authentication commands.
"opencode session"| Access session management commands.
"opencode mcp"| Access MCP management commands.
"opencode plugin"| Access plugin management commands.

Useful Help Commands

Command| Description
"opencode run --help"| Show options for running prompts.
"opencode serve --help"| Show server options.
"opencode auth --help"| Show authentication options.
"opencode session --help"| Show session options.
"opencode mcp --help"| Show MCP options.
"opencode plugin --help"| Show plugin options.

Copyable Command Examples

Display version

opencode --version

Display help

opencode --help

Start interactive mode

opencode

Run a prompt

opencode run "Write a Python script"

Use a specific model

opencode run --model provider/model "Your prompt"

Replace "provider/model" with an available model identifier.

🌐 Server Management

OpenCode can run as a server for supported remote clients.

Start the server

opencode serve

Set hostname and port

opencode serve --hostname 0.0.0.0 --port 4096

Server Options

Option| Description
"--hostname"| Set the server listening hostname.
"--port"| Specify the server port.
"--cors"| Configure allowed browser origins.
"--service"| Enable service mode.
"--stdio"| Use standard input/output transport.

Check the options supported by your installed version:

opencode serve --help

🤖 Models

List available models:

opencode models

Run a prompt using a selected model:

opencode run --model provider/model "Explain this code"

The available models depend on your configured AI providers and credentials.

🔐 Authentication

OpenCode provides authentication functionality for supported AI providers.

Display available authentication commands:

opencode auth --help

Use the help output to verify the exact login, logout, and credential-management syntax for your installed version.

Important: Never publish API keys, passwords, or authentication tokens.

💬 Sessions

OpenCode supports session management.

Display available session commands:

opencode session --help

Use the installed CLI help to check supported session operations and their arguments.

🔌 MCP and Plugins

MCP

Model Context Protocol (MCP) allows OpenCode to connect to external tools and services.

opencode mcp --help

Plugins

OpenCode supports plugin functionality.

opencode plugin --help

Always check compatibility and trust before connecting external services or installing third-party plugins.

⚙️ Configuration

OpenCode supports configuration for models, providers, agents, tools, and other settings.

Common configuration locations include:

opencode.json
~/.config/opencode/
~/.local/share/opencode/

Consult the official configuration documentation for the supported fields and file locations for your version.

📱 Termux and Ubuntu

OpenCode can also be used inside Ubuntu running through Termux.

Enter Ubuntu:

proot-distro login ubuntu

Check the OpenCode executable:

which opencode

Check its version:

opencode --version

Start OpenCode:

opencode

Start a server:

opencode serve --hostname 0.0.0.0 --port 4096

Note: Commands installed inside Ubuntu may not be directly accessible from the Termux shell.

🛠️ Troubleshooting

Problem| Suggested Solution
"opencode: command not found"| Check installation and PATH.
Incorrect version| Run "opencode --version".
Server not accessible| Check hostname, port, and server process.
Authentication failure| Check provider credentials.
Model unavailable| Run "opencode models".
MCP connection failure| Check MCP configuration and connectivity.
Plugin errors| Check plugin compatibility.
Termux cannot find OpenCode| Verify the correct Linux environment.

Diagnostic Commands

which opencode
opencode --version
opencode --help
opencode serve --help

🔒 Security

- Never commit API keys or passwords.
- Protect authentication credentials.
- Use authentication when hosting a server.
- Avoid exposing server ports publicly without appropriate protection.
- Review third-party plugins and MCP servers.
- Keep OpenCode updated.

🔗 Official Resources

Resource| Link
OpenCode Website| https://opencode.ai/
Official Documentation| https://opencode.ai/docs/
CLI Commands| https://opencode.ai/docs/cli/commands
Configuration| https://opencode.ai/docs/config/
Official GitHub| https://github.com/anomalyco/opencode

🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new branch.
3. Improve documentation or add verified examples.
4. Test commands against the relevant OpenCode version.
5. Submit a pull request.

Please mention the OpenCode version and operating system when submitting command-related changes.

📄 License

This project is licensed under the MIT License. See "LICENSE" (LICENSE).

---

<div align="center">OpenCode CLI Toolkit

One reference. Many workflows. Better development.

</div>
