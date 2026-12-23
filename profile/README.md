<div align="center">

<picture>
  <img src="./assets/brainwires-hero.jpg" alt="Brainwires" width="100%" />
</picture>

<br />

<h3>Real-time connectivity infrastructure, hosted services, and AI-native developer workspaces.</h3>

<p>
  <a href="https://reachmy.dev"><img src="https://img.shields.io/badge/Hosted_Remote_Desktop-reachmy.dev-4f8cff?style=for-the-badge" alt="reachmy.dev" /></a>
  <a href="https://qutty.org"><img src="https://img.shields.io/badge/Workspace-qutty.org-0f766e?style=for-the-badge" alt="qutty.org" /></a>
  <a href="https://rtci.dev"><img src="https://img.shields.io/badge/WebRTC_Engine-rtci.dev-14b8a6?style=for-the-badge" alt="rtci.dev" /></a>
  <a href="https://cloud.rtci.dev"><img src="https://img.shields.io/badge/Managed_RTC-cloud.rtci.dev-0284c7?style=for-the-badge" alt="cloud.rtci.dev" /></a>
  <a href="https://denext.dev"><img src="https://img.shields.io/badge/Framework-denext.dev-d97706?style=for-the-badge" alt="denext.dev" /></a>
  <a href="https://rullama.com"><img src="https://img.shields.io/badge/Local_AI-rullama.com-7c3aed?style=for-the-badge" alt="rullama.com" /></a>
  <a href="https://brainwires.net"><img src="https://img.shields.io/badge/Website-brainwires.net-334155?style=for-the-badge" alt="brainwires.net" /></a>
  <a href="https://youtube.com/@BrainwiresCortex"><img src="https://img.shields.io/badge/YouTube-@BrainwiresCortex-dc2626?style=for-the-badge" alt="YouTube" /></a>
</p>

</div>

---

## Hosted Products &amp; Infrastructure

### [ReachMyDevice](https://reachmy.dev) — Hosted E2EE Remote Desktop &amp; KVM-over-IP

Powered by open-source [`rtci-access`](https://github.com/rtci-dev/rtci-access). Install a lightweight host agent on macOS or Linux and connect from the native GPU viewer or a no-install browser viewer with WebAuthn passkeys.

- **End-to-end encrypted:** Media (`DTLS-SRTP`) and input/control (`SCTP`) are encrypted host-to-viewer; rendezvous and TURN relays only ever see ciphertext.
- **Free direct P2P &amp; self-hostable:** Direct LAN/STUN sessions are always free, or self-host the open-source stack on your own VPS with Docker.
- **Managed TURN Relay Plans:**
  - **Individual:** `$9/mo` (`$48 / 6-mo` or `$79/yr`) — 1 user, unlimited devices, 3 concurrent relayed sessions (5 on annual).
  - **Team / MSP:** `$49/mo` (`$264 / 6-mo` or `$468/yr`) — flat price for up to 10 seats, shared device fleet, 10 concurrent relays per member.
  - **Platform / OEM:** `$299+/mo` — embed white-label remote desktop &amp; KVM into robotics, kiosk, IoT, or SaaS products using offline HS256 JWTs (zero end-user PII stored on Brainwires servers).
- **Managed &amp; BYOC RTC ([`cloud.rtci.dev`](https://cloud.rtci.dev)):** Dedicated or Bring-Your-Own-Cloud TURN/TURNS (`5349`), SFU, WHIP/WHEP, and recording deployments in your VPC or on-prem hardware — including `aws-lc-fips` (FIPS 140-3) and CNSA 2.0 cipher-suite configurations. Contact [support@brainwires.net](mailto:support@brainwires.net).

---

## [Qutty](https://github.com/Brainwires/qutty) — Tiling Developer Workspace &amp; Coding-Agent Hub

A fast, all-in-one tiling workspace for macOS and Linux ([qutty.org](https://qutty.org)) built for humans working alongside coding agents — bringing terminals, editors, source control, browser tiles, remote desktops, and live CI monitoring into a single window.

- **Coding-Agent Native:** First-class GUI around Claude Code, Codex, and other harnesses, with a unified agent hub, MCP integration, and a voice companion.
- **All-in-One Workspace:** Persistent shells that survive quitting, dynamic tiling &amp; saved layouts, built-in Code / Markdown Preview / Markdown WYSIWYG / Hex editors, Source Control, native browser tiles, remote desktop (`RTCI Access`, VNC, RDP), and live [`Fleet`](https://github.com/Brainwires/fleet) CI control.
- **Flagship Denext App:** Built with [`Denext`](https://github.com/Brainwires/denext) and installable via Homebrew (`Brainwires/homebrew-tap`).

<div align="center">
  <img src="./assets/qutty-workspace.jpg" alt="Qutty Workspace — Code/Markdown/Hex Editors, Coding Agents & MCP Hub, Source Control, and Live Fleet CI Dashboard" width="96%" />
</div>

---

## Real-Time Communications ([`rtci-dev`](https://github.com/rtci-dev) Organization)

| Repository | Language | What It Does |
| :--- | :---: | :--- |
| **[rtci](https://github.com/rtci-dev/rtci)** | Rust | 31-crate sans-I/O pure-Rust WebRTC stack (`1.3`, MIT / Apache-2.0): ICE, DTLS 1.2/1.3 (CNSA 2.0 hybrid PQ with `ML-KEM-1024` + `ML-DSA-87` &amp; optional FIPS 140-3 via `aws-lc-fips`), SRTP/SFrame, SCTP, SFU, WHIP/WHEP, native `turns:` TLS, hardened TURN + optional Linux eBPF XDP offload, C11/C++17/JS FFI, and 125 Lean 4 formal proofs. See [rtci.dev](https://rtci.dev). |
| **[rtci-access](https://github.com/rtci-dev/rtci-access)** | Rust | Cross-platform, self-hostable E2EE remote desktop, KVM-over-IP &amp; remote terminal powering [reachmy.dev](https://reachmy.dev). |
| **[rtci-live](https://github.com/rtci-dev/rtci-live)** | Rust | Ultra-low-latency WHIP/WHEP live broadcasting, WebM/fMP4 recording, server-authoritative moderated chat, and SFrame-authenticated P2P CDN (`rtci-swarm`). |
| **[rtci-chat](https://github.com/rtci-dev/rtci-chat)** | Rust | Decentralized, censorship-resistant post-quantum E2EE messaging &amp; WebRTC calls ([parol.social](https://parol.social)). |
| **[rtci-host](https://github.com/rtci-dev/rtci-host)** · **[rtci-ffi](https://github.com/rtci-dev/rtci-ffi)** · **[rtci-ring](https://github.com/rtci-dev/rtci-ring)** | Rust | Async socket/media host driver, C11/C++17/JS FFI bindings, and memory-zeroizing `ring` fork. |
| **[rtci-chrome-ext](https://github.com/rtci-dev/rtci-chrome-ext)** · **[chromium-rtci](https://github.com/rtci-dev/chromium-rtci)** *(experimental)* | JS / Rust | Chrome MV3 extension and Chromium patch-overlay swapping `libwebrtc` for native `rtci` with head-to-head benchmarks. |

---

## Frameworks, AI &amp; DevOps Platforms

| Repository | Language | What It Does |
| :--- | :---: | :--- |
| **[rullama-framework](https://github.com/Brainwires/rullama-framework)** | Rust / Deno | Modular framework for building AI applications and agent workflows in Rust (with a Deno subset) — foundation behind [Rullama](https://github.com/Brainwires/rullama) ([rullama.com](https://rullama.com)) and [brainwires.dev](https://brainwires.dev). |
| **[denext](https://github.com/Brainwires/denext)** | TypeScript | Write-once Deno framework targeting web, iOS, Android, macOS, Windows, and Linux with Next.js/React/Expo-compatible APIs, built-in auth, and a Supabase-compatible backend. See [denext.dev](https://denext.dev). |
| **[fleet](https://github.com/Brainwires/fleet)** · **[gh-pro](https://github.com/Brainwires/gh-pro)** | TypeScript | Tray app, MCP servers, and shared GitHub webhook event hub for monitoring GitHub Actions and self-hosted runner pools. |

---

## Experimental

| Repository | Language | What It Does |
| :--- | :---: | :--- |
| **[thalora-web-browser](https://github.com/Brainwires/thalora-web-browser)** *(experimental)* | Rust | Experimental pure-Rust web browser exploring GPUI rendering, an embedded V8/Deno page runtime, and agent-native browsing. |

---

## Active Libraries, SDKs &amp; MCP Tools

Public packages and developer tools with recent commits:

| Repository | Language | What It Does |
| :--- | :---: | :--- |
| **[rust-supabase-client](https://github.com/Brainwires/rust-supabase-client)** | Rust | Unofficial full-featured Supabase client SDK for Rust (`supabase-client-sdk`). |
| **[ratatui-interact](https://github.com/Brainwires/ratatui-interact)** | Rust | Interactive TUI widgets, focus management, mouse handling, dialogs, tree views, and file explorer for `ratatui` ([docs.rs](https://docs.rs/ratatui-interact)). |
| **[project-rag](https://github.com/Brainwires/project-rag)** | Rust | MCP server for semantic codebase and git-history RAG using FastEmbed + LanceDB with hybrid vector + BM25 search. |
| **[jevwire](https://github.com/Brainwires/jevwire)** | TypeScript | Jev decision layer for AI agents: MCP server, embeddable `DecisionModel` library, and escalate-only Claude Code plugin. |
| **[react-skia-pack](https://github.com/Brainwires/react-skia-pack)** | TypeScript | GPU-accelerated React component library built on Google Skia via CanvasKit. |
| **[rsqlite-wasm](https://github.com/Brainwires/rsqlite-wasm)** | Rust / WASM | WebAssembly SQLite with built-in vector database support. |
| **[compute-engine](https://github.com/Brainwires/compute-engine)** | Rust / WASM | Computational engine with 400+ math, physics, and chemistry operations exposed via Rust, JSON, WASM, and MCP. |

---

<div align="center">

**[brainwires.net](https://brainwires.net)** &nbsp;&middot;&nbsp; **[reachmy.dev](https://reachmy.dev)** &nbsp;&middot;&nbsp; **[qutty.org](https://qutty.org)** &nbsp;&middot;&nbsp; **[rtci.dev](https://rtci.dev)** &nbsp;&middot;&nbsp; **[cloud.rtci.dev](https://cloud.rtci.dev)** &nbsp;&middot;&nbsp; **[denext.dev](https://denext.dev)** &nbsp;&middot;&nbsp; **[rullama.com](https://rullama.com)** &nbsp;&middot;&nbsp; **[YouTube @BrainwiresCortex](https://youtube.com/@BrainwiresCortex)** &nbsp;&middot;&nbsp; **[support@brainwires.net](mailto:support@brainwires.net)**

</div>
