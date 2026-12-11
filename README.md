<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img src="./assets/hero-dark.svg" width="100%" alt="sayhia — Local-First Craft Studio" />
</picture>

<br/>

<p>
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#flagship-apps">Flagship Apps</a> ·
  <a href="#reading-writing--creative">Reading &amp; Creative</a> ·
  <a href="#developer-tools--libraries">Dev Tools &amp; Libraries</a> ·
  <a href="#quick-install">Quick Install</a> ·
  <a href="#toolkit">Toolkit</a>
</p>

<p>
  <a href="https://github.com/sayhia/homebrew-tap"><img src="https://img.shields.io/badge/Homebrew-sayhia%2Ftap-111827?style=for-the-badge&logo=homebrew&logoColor=FBB040" alt="Homebrew Tap" /></a>
  <a href="https://github.com/sayhia?tab=repositories"><img src="https://img.shields.io/badge/Local--First-Zero%20Cloud-4F46E5?style=for-the-badge" alt="Local-First Zero Cloud" /></a>
  <a href="https://github.com/sayhia/klipra/releases/latest"><img src="https://img.shields.io/github/v/release/sayhia/klipra?style=for-the-badge&label=Klipra&color=0F172A" alt="Klipra Latest Release" /></a>
</p>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg" />
  <img src="./assets/pillars-dark.svg" width="100%" alt="Local-First & Private · Native Speed & Tactile UI · Zero-Bloat Engineering" />
</picture>

</div>

<br/>

## Flagship Apps

<table>
  <tr>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/sayhia/klipra"><strong>Klipra</strong></a>
        &nbsp;<a href="https://github.com/sayhia/klipra/releases/latest"><img src="https://img.shields.io/github/v/release/sayhia/klipra?style=flat-square&label=&color=6366F1" alt="Klipra release" align="absmiddle" /></a>
      </p>
      <p><em>Clipboard, distilled for macOS.</em> Native SwiftUI visual timeline, 3-mode Dynamic Island Notch Shelf, on-device Apple Vision OCR, and direct <code>⌘V</code> FIFO paste queue.</p>
      <p><code>SwiftUI</code> · <code>macOS 14+</code> · <code>Homebrew Cask</code></p>
    </td>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/sayhia/agenda"><strong>Agenda Butler · 日程管家</strong></a>
        &nbsp;<a href="https://github.com/sayhia/agenda/releases/latest"><img src="https://img.shields.io/github/v/release/sayhia/agenda?style=flat-square&label=&color=0891B2" alt="Agenda release" align="absmiddle" /></a>
      </p>
      <p>Local-first AI desktop calendar &amp; task manager with Smart NLP entry, an AI chat butler, conflict avoidance, Daily Briefing, Eisenhower matrix, and Bauhaus themes.</p>
      <p><code>Go</code> · <code>Wails v3</code> · <code>Vue 3</code> · <code>SQLite</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/sayhia/wgit"><strong>wgit</strong></a>
        &nbsp;<a href="https://github.com/sayhia/wgit/releases/latest"><img src="https://img.shields.io/github/v/release/sayhia/wgit?style=flat-square&label=&color=059669" alt="wgit release" align="absmiddle" /></a>
      </p>
      <p>Modern Git desktop workbench engineered for large monorepos — blobless clone, SVG multi-lane DAG history, hundreds-of-branches governance, word-level diff &amp; code search.</p>
      <p><code>Go</code> · <code>Wails v3</code> · <code>Vue 3</code> · <code>Tailwind v4</code></p>
    </td>
    <td width="50%" valign="top">
      <p>
        <a href="https://github.com/sayhia/hitool"><strong>HiTool</strong></a>
        &nbsp;<a href="https://github.com/sayhia/hitool/releases/latest"><img src="https://img.shields.io/github/v/release/sayhia/hitool?style=flat-square&label=&color=7C3AED" alt="HiTool release" align="absmiddle" /></a>
      </p>
      <p>All-in-one offline desktop toolbox bundling 62 local utilities across PDF, image, text, and developer workflows — tabbed, keyboard-driven, files never leave your machine.</p>
      <p><code>Go</code> · <code>Wails v3</code> · <code>Vue 3</code> · <code>SQLite</code></p>
    </td>
  </tr>
</table>

<br/>

## Reading, Writing & Creative

| Project | Highlights | Stack |
| :--- | :--- | :--- |
| **[Hive](https://github.com/sayhia/hive)** <a href="https://github.com/sayhia/hive/releases/latest"><img src="https://img.shields.io/github/v/release/sayhia/hive?style=flat-square&label=&color=1E293B" alt="Hive release" align="absmiddle" /></a> | *Signal over noise* — fast, local-first RSS reader with Source Hub, podcasts, streaming LLM translation &amp; scriptable JSON CLI | `Go` · `Wails v3` · `Vue 3` · `FTS5` |
| **[Hiread](https://github.com/sayhia/hiread)** | Local-first desktop ebook reader (EPUB, MOBI/AZW3, PDF, TXT, Markdown) with unified CJK/Latin typography &amp; full-text search | `Go` · `Wails v3` · `Vue 3` · `FTS5` |
| **[Sujian · 素笺](https://github.com/sayhia/sujian)** <a href="https://github.com/sayhia/sujian/releases/latest"><img src="https://img.shields.io/github/v/release/sayhia/sujian?style=flat-square&label=&color=1E293B" alt="Sujian release" align="absmiddle" /></a> | Time-capsule Markdown note app crafted in a *Paper &amp; Ink* design language with 6 ink palettes, tags &amp; FTS5 search | `Go` · `Wails v3` · `Vue 3` · `FTS5` |
| **[Shiguang Reader · 拾光阅读](https://github.com/sayhia/shiguang-reader)** <a href="https://www.npmjs.com/package/shiguang-reader"><img src="https://img.shields.io/npm/v/shiguang-reader?style=flat-square&label=npm&color=1E293B" alt="npm version" align="absmiddle" /></a> | Quiet local ebook reader plugin built for DeepSeek Harness with shelves, highlights, notes, bookmarks &amp; reading stats | `React` · `JavaScript` · `npm` |
| **[BrickDraft · 像素积木](https://github.com/sayhia/brickdraft)** | Turn photos or 1,024 built-in stickers into LEGO 1×1 micro-brick mosaics with real palette quantization, part BOM &amp; build guides | `Go` · `Wails v3` · `Vue 3` · `TS` |

<br/>

## Developer Tools & Libraries

| Project | Description | Stack |
| :--- | :--- | :--- |
| **[sqlengine](https://github.com/sayhia/sqlengine)** | Standalone pure-Go port of Python `sqlglot` (`v30.13.0`) — zero external dependencies, 21 SQL dialects, AST, transpiler, optimizer &amp; column lineage | `Pure Go` · `Zero Deps` |
| **[homebrew-tap](https://github.com/sayhia/homebrew-tap)** | Personal Homebrew Tap for installing macOS desktop apps (`Casks/`) and CLI tools (`Formula/`) | `Homebrew` · `Ruby` |

<br/>

## Quick Install

```bash
# macOS native clipboard & Dynamic Island Notch Shelf
brew install --cask sayhia/tap/klipra

# Pure-Go 21-dialect SQL parser & transpiler
go get github.com/sayhia/sqlengine

# Shiguang Reader plugin for DeepSeek Harness
npm install shiguang-reader
```

<br/>

## Toolkit

<div align="center">

<p>
  <img src="https://img.shields.io/badge/Go-0F172A?style=for-the-badge&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/Swift-0F172A?style=for-the-badge&logo=swift&logoColor=F05138" alt="Swift" />
  <img src="https://img.shields.io/badge/TypeScript-0F172A?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vue%203-0F172A?style=for-the-badge&logo=vuedotjs&logoColor=42B883" alt="Vue 3" />
  <img src="https://img.shields.io/badge/React-0F172A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
</p>

<p>
  <img src="https://img.shields.io/badge/SwiftUI-1E293B?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="SwiftUI" />
  <img src="https://img.shields.io/badge/Wails%20v3-1E293B?style=for-the-badge&logo=wails&logoColor=DF0000" alt="Wails v3" />
  <img src="https://img.shields.io/badge/SQLite%20FTS5-1E293B?style=for-the-badge&logo=sqlite&logoColor=38BDF8" alt="SQLite FTS5" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-1E293B?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vite-1E293B?style=for-the-badge&logo=vite&logoColor=A855F7" alt="Vite" />
</p>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img src="./assets/footer-dark.svg" width="100%" alt="Crafted locally · Shared openly · github.com/sayhia" />
</picture>

</div>
