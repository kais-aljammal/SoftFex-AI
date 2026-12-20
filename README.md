<p align="center">
  <img src="docs/assets/hero-banner.svg" alt="SoftFex AI — Desktop Review Island" width="100%" />
</p>

<p align="center">
  <a href="https://softfex-ai.vercel.app"><img alt="Live Website" src="https://img.shields.io/badge/Website-softfex--ai.vercel.app-0A66E6?style=flat&logo=vercel&logoColor=white" /></a>
  <a href="https://github.com/kais-aljammal/SoftFex-AI/releases/tag/v0.1.0-beta.1"><img alt="Windows x64 Beta" src="https://img.shields.io/badge/Windows_x64-v0.1.0--beta.1-0F172A?style=flat&logo=windows&logoColor=white" /></a>
  <img alt="Electron & TypeScript" src="https://img.shields.io/badge/Stack-Electron_%26_TypeScript-334155?style=flat" />
  <img alt="BYOK Claude" src="https://img.shields.io/badge/Review_Model-BYOK_Claude-B45309?style=flat" />
</p>

<p align="center">
  <strong><a href="https://github.com/kais-aljammal/SoftFex-AI/releases/download/v0.1.0-beta.1/SoftFex-AI-0.1.0-windows-x64-with-code.zip">⬇ Download Windows x64 ZIP</a></strong>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://softfex-ai.vercel.app">Try Live Preview ↗</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/kais-aljammal/SoftFex-AI/releases/tag/v0.1.0-beta.1">Release Notes</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#get-started-windows-x64-beta">Setup Guide</a>
</p>

---

## See It in Action

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://softfex-ai.vercel.app"><img src="docs/assets/softfex-website.png" alt="SoftFex AI desktop landing and finding state" width="100%" /></a><br />
      <sub><strong>State 1 · Finding</strong> — Independent Claude finding flags the exact line.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://softfex-ai.vercel.app"><img src="docs/assets/softfex-correction-preview.png" alt="SoftFex AI re-check clear state" width="100%" /></a><br />
      <sub><strong>State 3 · Re-check</strong> — Confirms the corrected scope cleared cleanly.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/review-loop.svg" alt="SoftFex AI 3-step review loop: Codex Diff Watcher, Claude Second Look, Fix and Re-check" width="100%" />
</p>

---

## Why a Separate Review Island?

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>🔍 Independent Model Review</strong><br /><br />
      Reviews Codex-authored diffs using Claude (BYOK Anthropic key) so the builder never grades its own homework.
    </td>
    <td width="50%" valign="top">
      <strong>🪟 Quiet Floating Desktop Island</strong><br /><br />
      Sits unobtrusively at the top edge of Windows x64 and expands only when you want to inspect findings or trigger a re-review.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>📎 Source-Cited Corrections</strong><br /><br />
      Every finding links to the exact file and line with a ready-to-paste correction prompt you can send straight back to Codex.
    </td>
    <td width="50%" valign="top">
      <strong>🔊 Optional Voice &amp; Zero Telemetry</strong><br /><br />
      Optional Deepgram TTS or native Windows voice readout. Keys stay inside masked local prompts — zero cloud telemetry.
    </td>
  </tr>
</table>

---

## Get Started (Windows x64 Beta)

1. **[Download the Windows x64 ZIP](https://github.com/kais-aljammal/SoftFex-AI/releases/download/v0.1.0-beta.1/SoftFex-AI-0.1.0-windows-x64-with-code.zip)** (`v0.1.0-beta.1`, app + tracked source).
2. Right-click → **Extract All**. Keep all extracted companion files together.
3. Launch **`SoftFex AI.exe`** and click the dark island at the top of your screen.
4. Click **Configure Anthropic key** and enter your API key in the masked local prompt.
5. **Choose project folder** → **Review settings** → **Enable AI review** → **Review Now**.

> [!NOTE]
> This unsigned Windows beta may trigger SmartScreen. Automatic Codex completion hooks require Node.js 24+, Python 3.11+, and an authenticated Codex CLI. No installer, Node.js, or Python is needed just to launch the packaged app.

<details>
<summary><strong>🛠️ Build From Source &amp; Security Checks</strong></summary>

```bash
git clone https://github.com/kais-aljammal/SoftFex-AI.git
cd SoftFex-AI
npm install
npm run build
```

- **Local-only keys:** Bring your own API key (Anthropic; optional Deepgram for voice).
- **Pre-push secret guard:** `.githooks/pre-push` + `scripts/check-staged-secrets.mjs` block accidental credential commits.
- **Smoke test suite:** Covers watcher, reviewer, navigation, security, voice, and workspace recovery via `scripts/smoke-*.mjs`.

</details>

---

<sub>Built by <a href="https://github.com/kais-aljammal">Kais Aljammal</a> &nbsp;·&nbsp; <a href="https://softfex-ai.vercel.app">softfex-ai.vercel.app</a></sub>
