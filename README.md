# acode

<div align="center">

  <img src="preview.png" alt="acode Model Selector Preview" />
  <h1>acode</h1>
  <p><strong>English</strong> | <a href="README_CN.md">简体中文</a></p>
  <p><strong>A terminal coding assistant CLI with native multi-provider support.</strong></p>
  <p>Built for practical development workflows that rely on third-party models, proxy gateways, custom authentication, and headless server environments.</p>
  <p>
    <a href="README.md"><img src="https://img.shields.io/badge/runtime-Bun%20%2B%20Node-3b82f6" alt="Runtime" /></a>
    <a href="README.md"><img src="https://img.shields.io/badge/config-~%2F.acode-8b5cf6" alt="Config" /></a>
    <a href="README.md"><img src="https://img.shields.io/badge/providers-Anthropic%20%2F%20OpenAI%20%2F%20Gemini-10b981" alt="Providers" /></a>
    <a href="README.md"><img src="https://img.shields.io/badge/status-active%20fork-f59e0b" alt="Status" /></a>
  </p>

</div>

---

## Recent Highlights

Updated **April 8, 2026**

- Added OpenAI Responses API prompt caching support to significantly reduce token costs and latency.
- Fixed an issue where compatible providers using `IP:port` Base URLs were mistakenly downgraded to the Anthropic request path.
- Fixed API request failures during multi-turn tool calls combined with automatic Plan Mode switching.
- Added an isolated OpenAI setup and deployment guide in [docs/OPENAI_SETUP_CN.md](docs/OPENAI_SETUP_CN.md).

See the [Detailed Changelog](#detailed-changelog) for full release history.

---

## Overview

`acode` is an actively maintained coding assistant CLI focused on making **third-party model gateways, proxy forwarding, custom authentication, and non-official deployments** reliable and straightforward to maintain.

Instead of wrapping external switchers around a CLI, `acode` builds **native multi-provider routing and authentication** directly into the CLI workflow.

**Typical use cases:**

- Invoke custom models and providers directly from a local terminal.
- Connect through Anthropic-compatible, OpenAI-compatible, or Gemini-compatible gateways.
- Switch cleanly between API Key, OAuth, and provider-specific authentication modes.
- Configure and run reliably on headless servers without a GUI.
- Keep configuration, login sessions, and model lists isolated in a dedicated directory.

---

## Why Native Multi-Provider Support

External switchers such as **CC Switch** can route third-party models into existing tools, but native support inside the CLI provides clear operational advantages:

- **Shorter request path**: Removes intermediate proxy/switching layers.
- **Self-contained workflow**: Provider selection, authentication, and model switching all happen inside the CLI.
- **Zero extra runtime components**: Works out of the box without running a separate switcher daemon.
- **Headless-friendly**: Easy to configure over SSH, in remote dev containers, or on GUI-less Linux/Windows servers.
- **Unified configuration**: Consistent config layout makes troubleshooting straightforward.

---

## Key Features

### 1. Native Multi-Provider Integration

Configure and switch between providers directly inside the CLI without external routing wrappers.

### 2. Per-Provider Isolated Authentication

Persists authentication state per `Provider + authMode` pair, preventing cross-provider token leakage or accidental auth mode reuse.

### 3. Custom Model Management

Maintain custom local model lists and pick non-default models interactively within the terminal UI.

### 4. Deep OpenAI Protocol Support

Beyond Anthropic-compatible routing, `acode` provides protocol-level OpenAI integration supporting:

- Chat Completions (`/chat/completions`)
- Responses API (`/responses`, including prompt cache keys)
- OAuth workflows

### 5. Isolated Config & Data Sandbox

Stores all state under `~/.acode` by default so configs, caches, and login sessions never collide with other CLI tools.

---

## Verified Models & Gateways

`acode` has been verified across three primary compatible gateway paths:

### 1. Anthropic-Compatible Gateways

For services, proxies, and aggregators exposing the Anthropic Messages / Claude API format.

| Model | Integration Path | Reasoning Effort | Thinking Display |
| :--- | :--- | :---: | :---: |
| `minimax-m2.7-highspeed` | Anthropic-compatible gateway | Yes | Yes |

### 2. OpenAI-Compatible Gateways

For platforms exposing OpenAI Chat Completions, Responses API, or OAuth endpoints.

| Model | Integration Path | Reasoning Effort | Thinking Display |
| :--- | :--- | :---: | :---: |
| `gpt-5.4` | OpenAI-compatible gateway via Chat Completions | Yes | Yes |
| `gpt-5.4` | OpenAI-compatible gateway via Responses | Yes | Yes |
| `gpt-5.4` | OpenAI-compatible gateway via OAuth | Yes | Yes |

### 3. Gemini-Compatible Gateways

For services exposing Gemini-compatible endpoints or Gemini CLI OAuth flows.

> Public builds do not embed Gemini OAuth client credentials. To use Gemini CLI OAuth, provide `GEMINI_OAUTH_CLIENT_ID` and `GEMINI_OAUTH_CLIENT_SECRET` via environment variables.

| Model | Integration Path | Reasoning Effort | Thinking Display |
| :--- | :--- | :---: | :---: |
| `gemini-3-flash-preview` | Gemini-compatible gateway | - | Yes |
| `gemini-3.1-pro-high` | Gemini-compatible gateway | - | Yes |

---

## Data Isolation & Configuration

All user data is stored in a dedicated directory:

- **Config root**: `~/.acode`
- **Global config file**: `~/.acode/.claude.json`

This keeps login sessions, provider endpoints, model lists, and caches cleanly separated across environments and easy to back up.

---

## Requirements & Installation

Ensure your environment meets the following prerequisites:

- **Bun** >= `1.3.5`
- **Node.js** >= `24`

### Install Dependencies

```bash
bun install
```

### Ensure Bun Is in `PATH`

Make sure Bun's global bin directory is in your `PATH` so `acode` is available after running `bun link`:

**macOS / Linux (bash / zsh):**

```bash
export BUN_INSTALL="$HOME/.bun"
export PATH="$BUN_INSTALL/bin:$PATH"
```

**Windows (PowerShell):**

```powershell
$env:BUN_INSTALL = "$HOME\.bun"
$env:PATH = "$env:BUN_INSTALL\bin;$env:PATH"
```

To persist for the current Windows user in PowerShell:

```powershell
[System.Environment]::SetEnvironmentVariable('BUN_INSTALL', "$HOME\.bun", 'User')
[System.Environment]::SetEnvironmentVariable(
  'PATH',
  "$HOME\.bun\bin;" + [System.Environment]::GetEnvironmentVariable('PATH', 'User'),
  'User'
)
```

**Windows (cmd):**

```cmd
set BUN_INSTALL=%USERPROFILE%\.bun
set PATH=%BUN_INSTALL%\bin;%PATH%
```

To persist in `cmd`:

```cmd
setx BUN_INSTALL "%USERPROFILE%\.bun"
setx PATH "%USERPROFILE%\.bun\bin;%PATH%"
```

Verify your environment:

```bash
which bun
echo $PATH
```

---

## Deployment & Usage

### Option 1: Global Source Link (Recommended)

From the repository root:

```bash
bun install
bun link
```

Then launch from any directory:

```bash
acode
```

- **Package name**: `@acode/cli`
- **CLI binary**: `acode`

*(If you encounter `command not found`, verify that `~/.bun/bin` is in your `PATH` and that `#!/usr/bin/env bun` resolves properly.)*

### Option 2: Link into Another Project

```bash
bun link @acode/cli
```

Or reference it in `package.json`:

```json
{
  "dependencies": {
    "@acode/cli": "link:@acode/cli"
  }
}
```

### Common Commands

- **Run in development mode**: `bun run dev`
- **Run globally linked CLI**: `acode`
- **Print version**: `bun run version`

---

## Authentication & Provider Routing

### Authentication Modes

1. **API Key (Recommended)**: Best for Anthropic-compatible and OpenAI-compatible gateways, proxies, and headless automation environments.
2. **OAuth**: Useful when browser callback is available and you want to authenticate with Codex or Gemini CLI OAuth quotas.
3. **Provider-Scoped Isolation**: Each `Provider + authMode` combination is persisted independently so switching providers or auth methods never overwrites another provider's credentials or causes unexpected startup states.

### Protocol-Level OpenAI Integration

Rather than adding a thin `Base URL` override, `acode` handles OpenAI protocol routing natively across:

- Chat Completions routing
- Responses API routing and cache key handling
- Model selector and authentication middleware alignment
- Request payload adaptation per protocol path

---

## Recommended Workflow

### Initial Setup

```bash
git clone https://github.com/xaioaoao/cloai-code.git
cd cloai-code
bun install
bun link
acode
```

### Updating

```bash
git pull
bun install
bun link
acode
```

---

## Built for Headless & Server Environments

Because provider switching, authentication, and configuration stay self-contained inside the CLI, `acode` works cleanly in:

- Headless Linux servers over SSH / tmux
- Windows Server Core terminals
- WSL (Windows Subsystem for Linux)
- Docker containers and Dev Containers

---

## Disclaimer

- This repository is an actively evolving unofficial fork and does not represent any official vendor release.
- Core provider workflows are tested in real-world setups, while niche protocol and gateway adapters continue to iterate.

---

## Acknowledgements

Special thanks to **doge-code** and its author for early inspiration and architectural references:

- Reference project: [https://github.com/HELPMEEADICE/doge-code.git](https://github.com/HELPMEEADICE/doge-code.git)

---

## Detailed Changelog

### April 8, 2026

- Fixed compatible providers being mistakenly downgraded to Anthropic request paths when the API Base URL uses an `IP:port` address.
- Fixed API request failures during multi-turn tool calling combined with automatic Plan Mode switching.

### April 4, 2026

- Added **Responses API prompt caching** support, reducing token costs by up to 90% and improving response speed.
- Fixed discontinuous replies caused by interleaved context.
- Added more reliable cache key handling for OpenAI-compatible routes.
- Added multimodal support and direct image pasting in the prompt box.

![Responses API cache preview](https://github.com/user-attachments/assets/d34682db-88be-49f0-af6f-c1e249f1a8fe)

Note: `/chat/completions` does not support prompt caching. Use the `/responses` endpoint for cache hits. Supported models include:

- `gpt-5.4`, `gpt-5.2`, `gpt-5.1-codex-max`, `gpt-5.1`, `gpt-5.1-codex`, `gpt-5.1-codex-mini`, `gpt-5.1-chat-latest`, `gpt-5`, `gpt-5-codex`, `gpt-4.1`
- Other models compatible with `prompt_cache_key`

### April 3, 2026

- Added Codex OAuth, Responses API, Gemini OAuth, and Vertex API support.
- Added configurable reasoning effort.
- Added streaming thinking / chain-of-thought output.
