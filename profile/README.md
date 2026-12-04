# CreativeUnCommons Software

**Deterministic, zero-dependency open-source AI agent infrastructure (`ZeroStack`, dual-licensed `MIT OR Apache-2.0`) and native Swift 6 Apple iOS/iPadOS engineering software (`Scanhaus` and `OmniCam`), founded and operated by J.C. Van Ocker.**

> GitHub's repository cards display only a single primary language by total byte count (`Python`), because every ZeroStack package pairs a pure **Python standard library** core (`0` external dependencies) with compiled native **Rust** parity crates and binaries (`*-rs`, plus **TypeScript** and **WebAssembly/WASI** in `ZeroMCP`).

---

## ZeroStack Open-Source Architecture (`Python` + `Rust`)

| Package | Languages | Role | Verified Speed | Docs |
| :--- | :--- | :--- | :--- | :--- |
| **[ZeroStack](https://github.com/creativeuncommons/ZeroStack)** | Python stdlib + Rust submodules | Unified 6-engine runtime pipeline, SQLite WAL / PostgreSQL persistence & cross-pillar defense | `< 2.1 ms` p95 composite (`0.85–1.01 ms` p50) | [Quickstart & Boundaries](https://creativeuncommonssoftware.com/zerostack/#quickstart) |
| **[ZeroMCP](https://github.com/creativeuncommons/ZeroMCP)** | Python, Rust, TypeScript & WASI | Raw JSON-RPC 2.0 MCP server/client (`stdio`, `10 MiB` frame cap, `!tools:*` scopes) | `7.9 µs` dispatch p50 | [Usage Guide](https://creativeuncommonssoftware.com/zerostack/#zeromcp) |
| **[HyperGate](https://github.com/creativeuncommons/HyperGate)** | Python stdlib + Rust (`Axum`/`Tokio`) | Okapi BM25 tool catalog pruner (~`95%` token savings) & runaway USD/turn circuit breaker | `0.142 ms` / 500 tools | [Pruning & HG-SEC-13](https://creativeuncommonssoftware.com/zerostack/#hypergate) |
| **[ZeroLeak](https://github.com/creativeuncommons/ZeroLeak)** | Python stdlib + Rust | Ephemeral RAM vault reversible PII & secrets firewall with zero disk secret persistence | `64.3 µs` mask p50 | [PII & ZLK-SEC-15](https://creativeuncommonssoftware.com/zerostack/#zeroleak) |
| **[ZeroLoop](https://github.com/creativeuncommons/ZeroLoop)** | Python stdlib + Rust | Commit-before-step SHA-256 hash-chained durable WAL state machine & `SIGKILL` recovery | `0.39–0.56 ms` commit | [Crash Recovery](https://creativeuncommonssoftware.com/zerostack/#zeroloop) |
| **[AgentTrace](https://github.com/creativeuncommons/AgentTrace)** | Python stdlib + Rust | W3C `traceparent` lineage & async single-writer WAL OTLP telemetry | `21.9 µs` span p50 | [Telemetry Setup](https://creativeuncommonssoftware.com/zerostack/#agenttrace) |
| **[ZeroGuard](https://github.com/creativeuncommons/ZeroGuard)** | Python stdlib + Rust CLI | Pre-execution shell argv lexer, `AGENTS.md`/`SKILL.md` linter & PII surrogate egress gate | `21.8 µs` Python / `3.6 ms` Rust CLI | [Policies & ZG-SEC-21](https://creativeuncommonssoftware.com/zerostack/#zeroguard) |

All seven ZeroStack repositories are dual-licensed under **Apache License 2.0** OR **MIT License** (`MIT OR Apache-2.0`) and cover the three documented architectural boundaries (`HG-SEC-13`, `ZLK-SEC-15`, `ZG-SEC-21`) with practical mitigation recipes on [creativeuncommonssoftware.com/zerostack](https://creativeuncommonssoftware.com/zerostack/#boundaries).

### Quick Start

```bash
git clone --recursive https://github.com/creativeuncommons/ZeroStack.git
cd ZeroStack && python3 -m unittest discover -s tests -v
```

---

## Apple Software (iOS & iPadOS)

Our mobile applications are engineered in **Swift 6** with on-device sensor pipelines and strict privacy guarantees (`NSPrivacyTracking = false`; application source repositories are proprietary/private, with full documentation and privacy disclosures hosted on our website):

- **[Scanhaus (iOS)](https://creativeuncommonssoftware.com/apps/scanhaus/)** — On-device spatial real estate & LiDAR/RoomPlan scanner exporting 2D floor plans and `.usdz`, `.glb`, and `.obj` 3D meshes with offline Keychain StoreKit 2 entitlements.
- **[OmniCam (iOS 26 & iPadOS 26)](https://creativeuncommonssoftware.com/apps/omnicam/)** — Dual-aspect creator camera capturing simultaneous watermark-free wide (`16:9`) and vertical (`9:16`) `.mov` video with Vision framing, social safe zones, unlimited free Dual 1080p recording on 6 GB+ RAM devices, and a LAN Wi-Fi Confidence Monitor.

---

## Documentation, Support & Agent Discovery

- **Website & Docs:** https://creativeuncommonssoftware.com/
- **ZeroStack How-To Hub:** https://creativeuncommonssoftware.com/zerostack/
- **Support:** https://creativeuncommonssoftware.com/support/ · [jc@creativeuncommonssoftware.com](mailto:jc@creativeuncommonssoftware.com)
- **Privacy Policy:** https://creativeuncommonssoftware.com/privacy/
- **Agent & LLM Index:** https://creativeuncommonssoftware.com/llms.txt · https://creativeuncommonssoftware.com/llms-full.txt
