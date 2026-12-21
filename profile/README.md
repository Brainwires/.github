<div align="center">

# Brainwires

**Real-time connectivity infrastructure and hosted services in Rust.**

<p>
  <a href="https://reachmy.dev"><img src="https://img.shields.io/badge/Hosted_Remote_Desktop-reachmy.dev-4f8cff?style=for-the-badge" alt="reachmy.dev" /></a>
  <a href="https://www.rtci.dev"><img src="https://img.shields.io/badge/WebRTC_Engine-rtci.dev-14b8a6?style=for-the-badge" alt="rtci.dev" /></a>
  <a href="https://brainwires.net"><img src="https://img.shields.io/badge/Website-brainwires.net-334155?style=for-the-badge" alt="brainwires.net" /></a>
  <a href="mailto:support@brainwires.net"><img src="https://img.shields.io/badge/Contact-support%40brainwires.net-0ea5e9?style=for-the-badge" alt="Contact" /></a>
</p>

</div>

---

## Hosted Products

### [ReachMyDevice](https://reachmy.dev) — Hosted E2EE Remote Desktop & KVM-over-IP
Powered by open-source [`rtci-access`](https://github.com/Brainwires/rtci-access). Install a lightweight host agent on macOS or Linux and connect from the native GPU viewer or a **no-install browser viewer** with WebAuthn passkeys.

- **End-to-end encrypted:** Media (`DTLS-SRTP`) and input/control (`SCTP`) are encrypted host-to-viewer; rendezvous and TURN relays only ever see ciphertext.
- **Free direct P2P & self-hostable:** Direct LAN/STUN sessions are always free, or self-host the open-source rendezvous on your own VPS.
- **Managed TURN Relay Plans:**
  - **Individual:** `$9/mo` (`$48 / 6-mo` or `$79/yr`) — 1 user, unlimited devices, 3 concurrent relayed sessions (5 on annual).
  - **Team / MSP:** `$49/mo` (`$264 / 6-mo` or `$468/yr`) — flat price for up to 10 seats, shared device fleet, 10 concurrent relays per member.
  - **Platform / OEM:** `$299+/mo` — embed white-label remote desktop & KVM into robotics, kiosk, IoT, or SaaS products using offline HS256 JWTs (zero end-user PII stored on Brainwires servers).

---

## Open-Source RTC Stack

| Repository | What It Does |
| :--- | :--- |
| **[`rtci`](https://github.com/Brainwires/rtci)** | Sans-I/O WebRTC implementation in Rust (`1.2`, MIT / Apache-2.0): ICE, DTLS 1.2/1.3 (including hybrid post-quantum & optional FIPS 140-3 via `aws-lc-fips`), SRTP/SFrame, SCTP, SFU, WHIP/WHEP, hardened TURN + optional Linux eBPF XDP offload, recording, ingest, and C11/C++17 FFI (`rtci-c`). See [benchmarks](https://www.rtci.dev/) and browser interop matrix on [rtci.dev](https://www.rtci.dev/). |
| **[`rtci-access`](https://github.com/Brainwires/rtci-access)** | Cross-platform, self-hostable E2EE remote desktop & KVM-over-IP powering [reachmy.dev](https://reachmy.dev). |
| **[`rtci-live`](https://github.com/Brainwires/rtci-live)** | Ultra-low-latency WHIP/WHEP live broadcasting, live WebM/fMP4 recording, and moderated DataChannel chat. |
| **[`rtci-chat`](https://github.com/Brainwires/rtci-chat)** | Decentralized, account-free E2EE voice, video, messaging, and file transfer. |
| **[`rtci-host`](https://github.com/Brainwires/rtci-host)** & **[`rtci-ffi`](https://github.com/Brainwires/rtci-ffi)** | Async socket/media host driver and dynamic FFI bindings for JavaScript and native runtimes. |

---

## Enterprise & Managed Infrastructure

- **Embedded / OEM Remote Access:** Multi-tenant relay & signaling API on [reachmy.dev](https://reachmy.dev) with offline JWT authentication, live session activity API, and per-tenant concurrency ceilings.
- **Managed & BYOC RTC (`RTCI Cloud`):** Dedicated or Bring-Your-Own-Cloud TURN, SFU, WHIP/WHEP, and recording deployments running in your VPC or on-prem hardware—including `aws-lc-fips` (FIPS 140-3) and CNSA 2.0 cipher-suite configurations.
- Reach out at **[support@brainwires.net](mailto:support@brainwires.net)** for Platform/OEM access or BYOC pilots.

---

## Selected Community Crates

Alongside our real-time infrastructure, Brainwires maintains a few standalone open-source Rust crates:

- **[`ratatui-interact`](https://github.com/Brainwires/ratatui-interact)** — Interactive TUI widgets and focus/mouse management for `ratatui`.
- **[`rust-supabase-client`](https://github.com/Brainwires/rust-supabase-client)** — Full-featured community Supabase SDK for Rust (`supabase-client-sdk`).

---

<div align="center">
  <a href="https://reachmy.dev">reachmy.dev</a> &nbsp;&middot;&nbsp;
  <a href="https://www.rtci.dev">rtci.dev</a> &nbsp;&middot;&nbsp;
  <a href="https://brainwires.net">brainwires.net</a> &nbsp;&middot;&nbsp;
  <a href="mailto:support@brainwires.net">support@brainwires.net</a>
</div>
