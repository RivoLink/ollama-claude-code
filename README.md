# Using Ollama with Claude Code

This documentation explains how to install and configure **Ollama** with **Claude Code** to run open source models locally.

---

## 1. Installing Claude Code

Claude Code is Anthropic's agentic coding tool. It reads, modifies, and executes code in your working directory.

**Official documentation:**
- [claude.com/product/claude-code](https://claude.com/product/claude-code)
- [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

### Via the install script (recommended)

**macOS / Linux**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irm https://claude.ai/install.ps1 | iex
```

### Via npm

**macOS / Linux / Windows**
```bash
npm install -g @anthropic-ai/claude-code
```

> **Note:** The npm installation is functional but may display deprecation warnings depending on the version.

---

## 2. Installing Ollama

Ollama exposes an Anthropic-compatible API, allowing Claude Code to connect to it and use local models.

**Official documentation:** [docs.ollama.com/integrations/claude-code](https://docs.ollama.com/integrations/claude-code)

### Installation

**macOS / Linux**
```bash
curl -fsSL https://ollama.com/install.sh | bash
```

**Windows**

Download and run the installer from [ollama.com/download](https://ollama.com/download), or via winget:
```powershell
winget install Ollama.Ollama
```

### Authentication / Account creation

If you are using Ollama cloud models, you need to authenticate:

**macOS / Linux / Windows**
```bash
ollama signin
```

Or create an account at [ollama.com](https://ollama.com) and follow the instructions. For purely local models, this step is not required.

### Starting the service in the background

**macOS / Linux**
```bash
ollama serve &
```

**Windows (PowerShell)**
```powershell
Start-Process ollama -ArgumentList "serve" -WindowStyle Hidden
```

> On Windows, Ollama can also launch automatically at startup via the installed application (system tray icon).

The service listens on `http://localhost:11434` by default.

### Downloading the model

**macOS / Linux / Windows**
```bash
ollama pull qwen3-coder:480b-cloud
```

> **Recommended models:** `qwen3-coder`, `glm-4.7`, `gpt-oss:20b`, `gpt-oss:120b`. Cloud models are available at [ollama.com/search?c=cloud](https://ollama.com/search?c=cloud).

> **Note:** Claude Code requires a large context window. A minimum of 64k tokens is recommended. See the [context length documentation](https://docs.ollama.com/context-length) to adjust this setting in Ollama.

---

## 3. Configuring the integration

### Quick setup (recommended)

Ollama provides an all-in-one command to configure and launch the integration:

**macOS / Linux / Windows**
```bash
ollama launch claude
```

To configure without launching immediately:

```bash
ollama launch claude --config
```

### Manual setup

If you prefer to configure manually, set the following environment variables.

**macOS / Linux** (add to `.bashrc`, `.zshrc`, etc.):
```bash
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_API_KEY=""
export ANTHROPIC_BASE_URL=http://localhost:11434
```

**Windows (PowerShell)** — for the current session:
```powershell
$env:ANTHROPIC_AUTH_TOKEN="ollama"
$env:ANTHROPIC_API_KEY=""
$env:ANTHROPIC_BASE_URL="http://localhost:11434"
```

To make them permanent on Windows:
```powershell
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN","ollama","User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY","","User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL","http://localhost:11434","User")
```

### Useful aliases

**macOS / Linux:**
```bash
# Use Claude Code with the default Ollama model
alias claude="claude --model qwen3-coder:480b-cloud"

# Skip permissions prompts (use with caution)
alias claude-yolo="claude --dangerously-skip-permissions"
```

Add these lines to your shell config file, then reload it:
```bash
source ~/.bashrc   # or source ~/.zshrc
```

**Windows (PowerShell)** — add to your PowerShell profile (`notepad $PROFILE`):
```powershell
function claude { claude.cmd --model qwen3-coder:480b-cloud @args }
function claude-yolo { claude.cmd --dangerously-skip-permissions @args }
```

---

## 4. Usage

Once configured, launch Claude Code as usual:

```bash
claude "Refactor this Python file to improve readability"
```

---

## Supported platforms

- Linux
- macOS
- Windows (natively via PowerShell)
- Android (via Termux)

---

## Resources

- [Ollama official documentation](https://docs.ollama.com/)
- [Claude Code × Ollama integration](https://docs.ollama.com/integrations/claude-code)
- [Claude Code on GitHub](https://github.com/anthropics/claude-code)
- [qwen3-coder model on Ollama](https://ollama.com/library/qwen3-coder)
- [Context length in Ollama](https://docs.ollama.com/context-length)

