# 2PixelCanvas — Official Releases & Installers

**Run Claude Code, OpenAI Codex, Cursor CLI, Antigravity CLI, and other terminal AI coding agents side by side on one desktop canvas (macOS, Windows, Linux).**

- **Website & Downloads:** https://www.2pixelspace.com/products/2pixelcanvas
- **Interactive Browser Demo:** https://www.2pixelspace.com/demo
- **Pricing & 7-Day Free Trial (No Card):** https://www.2pixelspace.com/pricing
- **Changelog:** https://www.2pixelspace.com/changelog
- **Build-in-Public YouTube Channel:** https://www.youtube.com/@2pixelspace (https://www.2pixelspace.com/channel)
- **Live AI Model Benchmarks:** https://arena.2pixelspace.com

> **Note:** 2PixelCanvas is closed-source desktop software (paid after a 7-day free trial, with 2PixelFlow included). This public repository hosts official installers and auto-update manifests (`latest.json`) only.

## Key Features

- **Bring Your Own AI CLIs:** Auto-detects Claude Code (`claude`), OpenAI Codex (`codex`), Cursor CLI (`cursor-agent`), Antigravity CLI (`agy`), Grok Build (`grok`), Muse Code (`muse`), GitHub Copilot CLI (`copilot`), OpenCode, Qwen Code, Amp, Factory Droid, Goose, Aider, or any custom CLI launch command. Uses your own accounts and usage limits — no token resale.
- **Per-Worker Git Worktree Isolation (v1.4.2+):** Parallel orchestrated workers can each run in an isolated Git worktree so concurrent edits stay apart.
- **Local Shared Memory (2PixelMemory):** Shares project decisions and completed turn summaries locally across agents on your machine.
- **Voice Commands & Codex Voice:** Spawn agents and direct prompts by name using on-device speech models or your own cloud provider key.
- **Phone Remote Control:** Monitor runs, inspect exact commands, and approve or deny prompts from your phone browser at `2pixelspace.com/remote` with push notifications.
- **Keychain-Encrypted Secrets:** Optional provider API keys are stored in your OS keychain or encrypted vault.
- **2PixelFlow Included:** Offline & cloud push-to-talk desktop voice dictation is included with every trial and paid 2PixelCanvas plan.

## Install

Download the latest build from the [Releases](https://github.com/tamanhansalia/2PixelCanvas-releases/releases) page or the [product download page](https://www.2pixelspace.com/products/2pixelcanvas#download):

- **macOS (Apple Silicon & Intel):** Download the `.dmg`, or install via Terminal (skips Gatekeeper quarantine):
  ```sh
  curl -fsSL https://www.2pixelspace.com/install.sh | sh
  ```
- **Windows (64-bit):** Download and run the `.exe` setup installer.
- **Linux (64-bit):** Download the `.AppImage`, mark it executable, and launch it.

### Auto-Updates

In the app: **Settings → Updates → Check for updates**.

## Guides

- [Apps to Run Claude Code and Codex Side by Side](https://www.2pixelspace.com/guides/apps-to-run-multiple-ai-coding-agents)
- [Claude Code vs Codex: When to Use Each (or Both)](https://www.2pixelspace.com/guides/claude-code-vs-codex)
- [Git Worktrees for Claude Code and Codex](https://www.2pixelspace.com/guides/git-worktrees-for-ai-coding-agents)
- [Voice Control for Claude Code and Codex](https://www.2pixelspace.com/guides/voice-control-ai-coding-agents)
- [Approve Claude Code & Codex Commands From Your Phone](https://www.2pixelspace.com/guides/approve-claude-code-from-phone)
