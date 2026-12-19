<p align="center">
  <img src="docs/assets/hero-banner.svg" alt="SoftFex AI — Desktop Review Island" width="100%" />
</p>

<p align="center">
  <strong>A second look before you ship.</strong><br />
  A compact Windows desktop island that independently reviews your Codex changes with Claude — inspect real source evidence, copy a correction prompt, and re-verify the fix.
</p>

<p align="center">
  <img alt="Series" src="https://img.shields.io/badge/SERIES-003-d62828?style=for-the-badge&labelColor=111114" />
  <a href="https://softfex-ai.vercel.app"><img alt="Website" src="https://img.shields.io/badge/SITE-LIVE-0a0a0a?style=for-the-badge&labelColor=111114" /></a>
  <a href="https://github.com/kais-aljammal/SoftFex-AI/releases/tag/v0.1.0-beta.1"><img alt="Release" src="https://img.shields.io/badge/WINDOWS_BETA-v0.1.0--beta.1-0a0a0a?style=for-the-badge&labelColor=111114" /></a>
  <img alt="Stack" src="https://img.shields.io/badge/STACK-ELECTRON_·_TS-242429?style=for-the-badge&labelColor=111114" />
</p>

<p align="center">
  <a href="https://softfex-ai.vercel.app">Live Website</a> &nbsp;·&nbsp;
  <a href="https://github.com/kais-aljammal/SoftFex-AI/releases/download/v0.1.0-beta.1/SoftFex-AI-0.1.0-windows-x64-with-code.zip">Download Windows x64 ZIP</a> &nbsp;·&nbsp;
  <a href="https://github.com/kais-aljammal/SoftFex-AI/releases/tag/v0.1.0-beta.1">Release Notes</a>
</p>

---

## Preview

<p align="center">
  <a href="https://softfex-ai.vercel.app">
    <img src="docs/assets/softfex-website.png" alt="SoftFex AI landing page and interactive review island preview" width="92%" />
  </a>
</p>

<p align="center">
  <img src="docs/assets/softfex-correction-preview.png" alt="SoftFex AI correction preview state" width="92%" />
</p>

<p align="center"><sub>Interactive website illustration showing the finding → correction → re-review state machine.</sub></p>

---

## How the Review Loop Works

```mermaid
flowchart LR
    CDX["1. Codex Builds\nLocal code changes"] --> WTC["2. SoftFex Watcher\nDetects diff & scope"]
    WTC --> REV["3. Claude Review\nIndependent second look"]
    REV --> ISL["4. Desktop Island\nSource-cited findings"]
    ISL --> FIX["5. Correction Prompt\nCopy back to Codex"]
    FIX --> CDX
```

---

## Key Capabilities

| Feature | Detail |
| :--- | :--- |
| **Independent Model Review** | Reviews Codex-authored diffs using Claude (BYOK Anthropic key) so the builder doesn't grade its own homework. |
| **Always-Quiet Desktop Island** | Compact floating top-edge overlay on Windows x64; expands only when you want to inspect findings or trigger a re-review. |
| **Source-Grounded Findings** | Each issue cites the exact file and line with a ready-to-paste correction prompt. |
| **Optional Voice Readout** | Supports Deepgram TTS or native Windows system voice for hands-free completion cues. |
| **Local-First & Zero Telemetry** | Keys stay in local masked setup prompts. No installer, Node.js, or Python needed just to launch the packaged app. |

---

## Get Started (Windows x64 Beta)

1. **[Download the Windows x64 ZIP](https://github.com/kais-aljammal/SoftFex-AI/releases/download/v0.1.0-beta.1/SoftFex-AI-0.1.0-windows-x64-with-code.zip)** (`v0.1.0-beta.1`, app + tracked source).
2. Right-click → **Extract All**. Keep all extracted companion files together.
3. Launch **`SoftFex AI.exe`** and click the dark island at the top of your screen.
4. Click **Configure Anthropic key** and enter your API key in the masked local prompt.
5. **Choose project folder** → **Review settings** → **Enable AI review** → **Review Now**.

> **Note:** This unsigned Windows beta may trigger SmartScreen. Automatic Codex completion hooks require Node.js 24+, Python 3.11+, and an authenticated Codex CLI.

### Build From Source

```bash
git clone https://github.com/kais-aljammal/SoftFex-AI.git
cd SoftFex-AI
npm install
npm run build
```

---

## Security & Privacy

- Bring your own API key (Anthropic; optional Deepgram for voice).
- Secret-check pre-push hook (`.githooks/pre-push` + `scripts/check-staged-secrets.mjs`) prevents accidental credential commits.
- Comprehensive smoke suite covering watcher, reviewer, navigation, security, voice, and workspace recovery in `scripts/smoke-*.mjs`.

---

<p align="center">
  <sub>N° MMXXVI / 003 &nbsp;·&nbsp; <a href="https://softfex-ai.vercel.app">SOFTFEX-AI.VERCEL.APP</a> &nbsp;·&nbsp; <a href="https://github.com/kais-aljammal/web-dev-skills">WEB DEV SKILLS</a> &nbsp;·&nbsp; <a href="https://kais.live">KAIS.LIVE &gt;</a></sub>
</p>
