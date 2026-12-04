# Klarity

> *Don't overthink. That's my job.*

**Klarity** is a pre-code desktop workspace for macOS & Windows to organize requirement specifications (`requirement.md`), visualize process & impact flowcharts, and generate implementation blueprints with effort estimation (`blueprint.md`) before touching code.

## Download

Get the latest installer for **macOS (`.dmg`)** and **Windows (`.exe`)** on the [**Releases**](https://github.com/wsaefulloh/klarity-releases/releases) page.

### Prerequisites (AI Provider)
Configure at least one AI provider inside **Settings**:
- **Antigravity CLI (`agy`)** or **Claude Code CLI (`claude`)** signed in locally, or
- **Ollama** (`http://localhost:11434`) / any **OpenAI-compatible** local LLM server.

### macOS First Launch Note
If macOS Gatekeeper warns about an unsigned build, run once in Terminal after moving `klarity.app` to Applications:
```bash
xattr -cr /Applications/klarity.app
```

## Feedback & Bug Reports
Please open an issue in the [**Issues**](https://github.com/wsaefulloh/klarity-releases/issues) tab.
