<div align="center">

<picture>
  <img src="./assets/brainwires-hero.jpg" alt="Brainwires — The Unified AI-Native Developer Stack" width="100%" />
</picture>

<br />

<h3>Building the unified, local-first, AI-native developer stack — from Rust &amp; WebGPU inference to write-once apps and the workspace that brings it all together.</h3>

<p>
  <a href="https://brainwires.net"><img src="https://img.shields.io/badge/Website-brainwires.net-0ea5e9?style=for-the-badge&logo=globe&logoColor=white" alt="brainwires.net" /></a>
  <a href="https://qutty.org"><img src="https://img.shields.io/badge/Workspace-Qutty-14b8a6?style=for-the-badge&logo=windowsterminal&logoColor=white" alt="Qutty" /></a>
  <a href="https://denext.dev"><img src="https://img.shields.io/badge/Framework-Denext-f59e0b?style=for-the-badge&logo=deno&logoColor=white" alt="Denext" /></a>
  <a href="https://rullama.com"><img src="https://img.shields.io/badge/Local_AI-Rullama-a855f7?style=for-the-badge&logo=rust&logoColor=white" alt="Rullama" /></a>
  <a href="https://youtube.com/@BrainwiresCortex"><img src="https://img.shields.io/badge/YouTube-@BrainwiresCortex-ef4444?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>
</p>

</div>

---

## The Vision: One Unified AI-Native Workspace

Modern software engineering is fragmented across a dozen disconnected windows: a terminal emulator, an IDE, a git GUI, a browser, a CI dashboard, remote desktop clients, and AI agent chats that cannot see or coordinate with each other.

**Brainwires is building the cohesive alternative — open source, local-first, and engineered from the ground up for humans working alongside AI agents:**

- **[Qutty](https://github.com/Brainwires/qutty)** sits at the center as the **one-stop tiling developer workspace and upcoming IDE for [Denext](https://github.com/Brainwires/denext)** — combining terminals, headless coding agents, built-in VS Code-style editors (Code, Markdown Preview, Markdown WYSIWYG, and Hex), Visual Studio-parity Source Control, native web browser tiles, zero-install remote desktops (RTCI Access, VNC, RDP), and live **Fleet** CI control inside one fast window.
- **[Denext](https://github.com/Brainwires/denext)** lets you write an app once in TypeScript/Deno and ship natively to web, macOS, Windows, Linux, iOS, and Android — with zero runtime npm bloat and Qutty itself serving as our flagship production desktop proof-point.
- **[Fleet](https://github.com/Brainwires/fleet)**, **[RTCI Access](https://github.com/Brainwires/rtci-access)**, **[Rullama](https://github.com/Brainwires/rullama)**, **[Thalora](https://github.com/Brainwires/thalora-web-browser)**, **[Brainwires Framework](https://github.com/Brainwires/rullama-framework)**, and **[rtci](https://github.com/Brainwires/rtci)** power the infrastructure beneath — CI runner control, E2E-encrypted remote access, local WebGPU inference, pure-Rust headless browsing, and sans-IO WebRTC.

<div align="center">
  <img src="./assets/brainwires-ecosystem.jpg" alt="Brainwires Ecosystem Architecture — Qutty at the center connecting Denext, Fleet, ReachMyDevice, Rullama, Thalora, Brainwires Framework, and rtci" width="96%" />
  <br />
  <sub><em>How the Brainwires ecosystem snaps together around Qutty as the unified developer workspace &amp; Denext IDE.</em></sub>
</div>

<br />

<div align="center">
  <img src="./assets/qutty-workspace.jpg" alt="Qutty One-Stop Workspace & Denext IDE — Code/Markdown/Hex Editor, Coding Agents & MCP Hub, Visual Studio-parity Source Control, and Live Fleet CI Dashboard" width="96%" />
  <br />
  <sub><em>Inside Qutty: Code, Markdown WYSIWYG &amp; Hex editors · Coding Agents &amp; MCP Hub · Visual Studio-parity Source Control · Live Fleet CI &amp; Remote Desktop.</em></sub>
</div>

---

## Flagship Stack

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/qutty">Qutty</a></h3>
      <p><strong>The one-stop tiling developer workspace &amp; upcoming IDE for Denext.</strong></p>
      <ul>
        <li><strong>Dynamic Tiling &amp; Free-Form:</strong> Cascade, spiral, grid, monocle, tile groups, saved layouts, and shells that survive quitting.</li>
        <li><strong>Built-in Editors:</strong> VS Code-style Code/Text editor, split Markdown Preview, Markdown WYSIWYG editor, and Hex viewer/editor.</li>
        <li><strong>Visual Studio-Parity Source Control:</strong> Unified &amp; side-by-side diffs, hunk staging, 3-way conflict resolution (Ours/Theirs/Both), commit search, cherry-pick/revert/reset, merge/rebase, tags &amp; worktrees.</li>
        <li><strong>AI-Native Hub:</strong> Headless Claude Code, Codex, Ollama &amp; ACP tiles, per-terminal MCP server, Agent Mode sandbox, and voice companion.</li>
        <li><strong>Fleet + Remote + Web Built In:</strong> Interactive Fleet CI dashboard tile, native WebView browser tiles, zero-install RTCI Access, VNC (RFB 3.8), and Windows RDP managers.</li>
      </ul>
      <p><a href="https://qutty.org">qutty.org</a> · <code>brew install --cask brainwires/tap/qutty</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/denext">Denext</a></h3>
      <p><strong>Write it once, ship it everywhere — one Deno codebase for web, desktop &amp; mobile.</strong></p>
      <ul>
        <li><strong>True Cross-Platform:</strong> Ship to Web, macOS, Windows, Linux, iOS, and Android from a single TypeScript project.</li>
        <li><strong>Familiar APIs, Zero Runtime Bloat:</strong> Run Next.js, React, and Expo patterns with a tiny built-in React core and native desktop extensions.</li>
        <li><strong>Batteries Included:</strong> Auth, passkeys, secure Keychain storage, native multi-WebView hosting, and a Supabase-compatible backend.</li>
        <li><strong>Battle-Tested Daily:</strong> Powers Qutty and Fleet in production across macOS, Linux, and Windows.</li>
      </ul>
      <p><a href="https://denext.dev">denext.dev</a> · <a href="https://github.com/Brainwires/nix-denext">Nix Flake</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/fleet">Fleet</a></h3>
      <p><strong>CI &amp; self-hosted runner control tower — standalone or embedded right inside Qutty.</strong></p>
      <ul>
        <li><strong>Live Pool Awareness:</strong> Real-time runner slots, queue depth, active job lanes, and host CPU/RAM/disk telemetry.</li>
        <li><strong>Zero-Polling MCP Servers:</strong> Built-in MCP tools so AI coding agents watch and wait on CI reactively without wasting GitHub API budget.</li>
        <li><strong>Native Qutty Integration:</strong> Live switcher-bar health pill and interactive Fleet dashboard tile right next to your code and PRs.</li>
      </ul>
      <p><a href="https://github.com/Brainwires/fleet/releases">Releases</a> · <a href="https://github.com/Brainwires/gh-pro">gh-pro Hub</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/rtci-access">RTCI Access</a></h3>
      <p><strong>End-to-end-encrypted WebRTC remote desktop powered by <code>rtci 1.0</code> — built straight into Qutty or self-hosted.</strong></p>
      <ul>
        <li><strong>Cryptographic Host Verification:</strong> Ed25519 v3 host proofs, TOFU key pinning, SAS verification codes, and discoverable WebAuthn passkeys.</li>
        <li><strong>Zero-Install Client in Qutty &amp; Browser:</strong> Sign in at <code>reachmy.dev</code>, open the console internally, and tile remote desktops alongside local terminals with crisp native-res zoomed text.</li>
        <li><strong>Self-Host Everything:</strong> Deploy lightweight <code>rtci-accessd</code> host agents (HW VideoToolbox/VA-API/NVENC/Media Foundation H.264) and your own rendezvous + TURN server.</li>
      </ul>
      <p><a href="https://reachmy.dev">reachmy.dev</a> · <a href="https://github.com/Brainwires/rtci-access">github.com/Brainwires/rtci-access</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/rullama">Rullama</a></h3>
      <p><strong>Browser-resident Gemma 4 inference in pure Rust &rarr; WebAssembly + WebGPU.</strong></p>
      <ul>
        <li><strong>Bit-Identical Local GPU Inference:</strong> Loads standard GGUF files via hand-written WGSL shaders — never touches a remote server.</li>
        <li><strong>Multimodal &amp; On-Device:</strong> Vision + audio towers on the same WebGPU device; streams Q4_K_M tokens even on mobile hardware.</li>
        <li><strong>In-Browser LoRA Fine-Tuning:</strong> Backward kernels &amp; Adam over GPU buffers with safetensors export and streaming OPFS/range loads.</li>
      </ul>
      <p><a href="https://rullama.com">rullama.com</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/rullama-framework">Brainwires Framework</a></h3>
      <p><strong>Modular Rust + Deno framework of 32+ crates for building complete AI systems.</strong></p>
      <ul>
        <li><strong>Multi-Provider &amp; MCP:</strong> Unified <code>Provider</code> trait across Anthropic, OpenAI, Google, Ollama, and local LLMs with full MCP client/server.</li>
        <li><strong>Autonomous Orchestration:</strong> Hierarchical task decomposition, multi-agent networking (IPC/TCP/A2A/PubSub), and MDAP voting.</li>
        <li><strong>RAG, Audio &amp; Training:</strong> AST-aware hybrid vector + BM25 search, STT/TTS, ChaCha20-Poly1305 storage, and local LoRA/QLoRA via Burn.</li>
      </ul>
      <p><a href="https://brainwires.dev">brainwires.dev</a> · <a href="https://crates.io/crates/brainwires">crates.io</a> · <a href="https://docs.rs/brainwires">docs.rs</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/thalora-web-browser">Thalora</a></h3>
      <p><strong>Pure-Rust headless web browser engineered for AI agents — zero Chromium dependency.</strong></p>
      <ul>
        <li><strong>Real JS &amp; Modern Web APIs:</strong> Boa ES2017–2025 engine, Fetch, WebSocket, WebRTC, WebAssembly, Service Workers, WebGL &amp; Web Crypto.</li>
        <li><strong>AI-First Architecture:</strong> Persistent AI Memory Heap surviving context compaction, 17+ MCP tools, and Chrome DevTools Protocol.</li>
        <li><strong>Single Static Binary:</strong> Deploy anywhere with zero external browser runtimes and 650+ passing tests.</li>
      </ul>
      <p><a href="https://thalora.dev">thalora.dev</a> · <a href="https://crates.io/crates/thalora">crates.io</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Brainwires/rtci">rtci 1.0</a></h3>
      <p><strong>Production 1.0 sans-IO WebRTC engine in Rust — #1 across all 7 WebRTC stacks on loopback, WAN, TURN, and live SFU benchmarks.</strong></p>
      <ul>
        <li><strong>26 Unified 1.0.0 Crates:</strong> Sans-IO ICE, DTLS 1.3 (Post-Quantum ML-KEM / CNSA 2.0 / FIPS 140-3), SCTP, SRTP/SFrame, SFU, WHIP/WHEP, TURN, HW video/audio, and C11 FFI (<code>rtci-c</code>).</li>
        <li><strong>Complete Ecosystem:</strong> Paired with <a href="https://github.com/Brainwires/rtci-access">RTCI Access</a>, <a href="https://github.com/Brainwires/rtci-chat">RTCI Chat</a>, <a href="https://github.com/Brainwires/rtci-host">rtci-host</a>, <a href="https://github.com/Brainwires/rtci-ffi">rtci-ffi</a>, and memory-zeroizing <a href="https://github.com/Brainwires/rtci-ring">rtci-ring</a>.</li>
        <li><strong>Verified &amp; Reproducible:</strong> 8,700+ tests, 169 fuzz targets, 6-browser cross-platform CI interop, and 114-spec conformance audit.</li>
      </ul>
      <p><a href="https://rtci.dev">rtci.dev</a> · <a href="https://crates.io/crates/rtci">crates.io</a> · <a href="https://rtci.dev/docs/benchmarks">benchmarks</a></p>
    </td>
  </tr>
</table>

---

## Focused Libraries, MCP Servers &amp; Tools

| Project | Language | What It Does |
| :--- | :---: | :--- |
| **[ratatui-interact](https://github.com/Brainwires/ratatui-interact)** | Rust | Interactive TUI widgets for `ratatui` with focus management, mouse hit-testing, inputs, menus, dialogs, tree views &amp; file explorer. |
| **[project-rag](https://github.com/Brainwires/project-rag)** | Rust | MCP server for semantic codebase &amp; git-history RAG using FastEmbed + LanceDB with hybrid vector + BM25 search. |
| **[jevwire](https://github.com/Brainwires/jevwire)** | TypeScript | Jev decision layer for AI agents: MCP server, embeddable `DecisionModel` library, and escalate-only Claude Code plugin. |
| **[tool-orchestrator](https://github.com/Brainwires/tool-orchestrator)** | Rust | Model-agnostic Programmatic Tool Calling — LLMs write Rhai scripts to orchestrate multiple tools in one shot. |
| **[rsqlite-wasm](https://github.com/Brainwires/rsqlite-wasm)** | Rust / WASM | WebAssembly SQLite with built-in vector search powering browser-side data tooling. |
| **[opfs-extension](https://github.com/Brainwires/opfs-extension)** | TypeScript | Chrome DevTools extension for browsing &amp; editing any origin's OPFS, including a full SQLite IDE (`npx brainwires-opfs`). |
| **[compute-engine](https://github.com/Brainwires/compute-engine)** | Rust / WASM | 400+ mathematical operations (calculus, tensors, linear algebra, physics) exposed via Rust, JSON, WASM &amp; MCP. |
| **[RTCI Chat](https://github.com/Brainwires/rtci-chat)** | Rust | Decentralized, censorship-resistant E2EE messaging &amp; WebRTC calls powered by `rtci` — cryptographic device identities, MLS groups, onion routing &amp; decoy mode. |

---

## Engineering Principles

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <h4>Performance First</h4>
      <p>Core engines written in Rust and compiled to native or WebAssembly + WebGPU for instant startup and zero bloat.</p>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>AI-Native by Design</h4>
      <p>First-class MCP servers, deterministic agent sandboxes, and reactive tooling built so humans and agents share one workspace.</p>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>Local-First &amp; Sovereign</h4>
      <p>Your models, keys, terminals, source control, runners, and remote hosts stay on hardware you control.</p>
    </td>
  </tr>
</table>

---

<div align="center">

### Connect with Brainwires

**[brainwires.net](https://brainwires.net)** &nbsp;&middot;&nbsp; **[YouTube @BrainwiresCortex](https://youtube.com/@BrainwiresCortex)** &nbsp;&middot;&nbsp; **[support@brainwires.net](mailto:support@brainwires.net)**

<sub><em>Building tools that think alongside you.</em></sub>

</div>
