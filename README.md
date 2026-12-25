<p align="center">
  <img src="assets/portfolio_banner.jpg" alt="LIMITLESS — Silicon-to-Cloud Security, Post-Quantum Cryptography & Systems Engineering Portfolio" width="100%" />
</p>

<h1 align="center">LIMITLESS (Barbu Mario-Mihael)</h1>

<p align="center">
  <strong>Silicon-to-Cloud Hardware Assurance • Post-Quantum Cryptography • Binary Analysis & Fuzzing • Cyber-Defense Systems (Rust <code>#![no_std]</code> &amp; Go 1.24)</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Repositories-21%20(9%20Public%20%7C%2012%20Private)-0ea5e9?style=for-the-badge" alt="21 Repositories" />
  <img src="https://img.shields.io/badge/Verified%20Tests-1%2C024%20Top--Level%20(1%2C056%20Cases)-10b981?style=for-the-badge" alt="1024 Verified Tests" />
  <img src="https://img.shields.io/badge/Portfolio%20Score-9.4%20%2F%2010%20(S%2B)-f59e0b?style=for-the-badge" alt="Portfolio Score 9.4/10" />
  <img src="https://img.shields.io/badge/License-Proprietary%20%E2%80%94%20All%20Rights%20Reserved-dc2626?style=for-the-badge" alt="Proprietary License" />
</p>

<!-- =========================================================================
     DRAFT PUBLISHING GUIDE (REMOVE THIS BLOCK BEFORE MAKING REPO PUBLIC)
     =========================================================================
     This GitHub Profile README repo (`labsfrontier/labsfrontier`) is currently
     PRIVATE so only you can preview it.
     - Keep Section A (9 Public Flagships) as-is.
     - In Section B (12 Private Vault), delete or edit any tool row or
       <details> block you prefer not to advertise publicly.
     - When ready to publish on https://github.com/labsfrontier, delete this
       guide block and switch repository visibility:
       Settings -> Danger Zone -> Change visibility -> Make public.
     ========================================================================= -->

> **Draft Preview (Private):** Acest repository special (`labsfrontier/labsfrontier`) este **Privat** în acest moment. Îl poți revizui vizual direct pe GitHub, poți păstra sau elimina orice rând/secțiune din **Secțiunea B (Private Vault)** și, când ești mulțumit, îl poți trece pe **Public** din `Settings → Danger Zone → Change visibility` pentru a apărea automat în capul profilului **https://github.com/labsfrontier**.

---

## Executive Engineering Profile

All 21 systems in this portfolio are engineered from first principles with **`#![forbid(unsafe_code)]`** in core Rust crates, **zero external dependencies (`CGO_ENABLED=0`)** across Go control planes, **zero `.unwrap()` / `panic!()`** in production code, **strict CSP / zero-CDN / XSS-free** embedded web consoles, and **100% deterministic, reproducible test suites** (`1,024` top-level tests / `1,056` cases verified locally with zero warnings and zero race conditions).

| Metric | Verified Coverage |
|---|---|
| **Total Portfolio** | **21 Repositories** (**9 Public Flagships** + **12 Private / NDA Vault**) |
| **Overall Power Rating** | **9.4 / 10** (`3× Tier S+`, `3× Tier S`, `7× Tier A+`, `8× Tier A / A-`) |
| **Disciplines Covered** | **BlueTeam** (Hardware Root-of-Trust, PQ Crypto, Embedded, AI Containment, DFIR, SIGINT, Network) • **RedTeam** (Fuzzing, Universal Decompilation, Hardware SCA, Symbolic Execution, Binary Audit) • **PurpleTeam** (Adversary Emulation, Nash Game Theory, Sigma Auto-Hardening, Closed-Loop Remediation) |
| **Verification Discipline** | `RUSTFLAGS="-D warnings"`, `cargo check --no-default-features` (`#![no_std]`), `go test -race -count=1 ./...`, live Rust↔Go E2E & stress suites |
| **Licensing** | **Proprietary Source-Available Security & Evaluation License — All Rights Reserved** ([LICENSE](LICENSE)) |

---

## Section A — Public Flagship Showcase (9 Live Repositories)

*Click any repository name to open the live GitHub repository, or click **Preview** to jump directly to its visual emblem and implemented operational scenarios.*

| # | Repository | Team Tag | Power Rating | Stack | Verified Tests | Scenarios Preview |
|---:|---|---|:---:|---|---:|:---:|
| 1 | [**veriboot-tpm**](https://github.com/labsfrontier/veriboot-tpm) *(v2.0.0)* | **BlueTeam** *(Hardware Root-of-Trust)* | **9.9 / 10** `S+` | Rust `#![no_std]` 3-crate + Go 1.24 + 5-Tab Console | **220** | [Preview](#tool-veriboot-tpm) |
| 2 | [**hyperion-forge**](https://github.com/labsfrontier/hyperion-forge) | **RedTeam / PurpleTeam** *(Vuln Research)* | **9.7 / 10** `S+` | Rust 3-crate + Go 1.24 + Web Studio | **117** | [Preview](#tool-hyperion-forge) |
| 3 | [**pq-horizon**](https://github.com/labsfrontier/pq-horizon) | **BlueTeam** *(Post-Quantum Crypto)* | **9.5 / 10** `S+` | Pure Safe Rust 4-crate Workspace | **92** | [Preview](#tool-pq-horizon) |
| 4 | [**silicon-sca**](https://github.com/labsfrontier/silicon-sca) | **RedTeam / BlueTeam** *(Hardware SCA)* | **9.0 / 10** `A+` | Pure Safe Rust | **29** | [Preview](#tool-silicon-sca) |
| 5 | [**encrypted-uart-rs**](https://github.com/labsfrontier/encrypted-uart-rs) | **BlueTeam** *(Embedded Security)* | **8.8 / 10** `A+` | Rust `#![no_std]` + Wokwi ESP32-C3 | **30** | [Preview](#tool-encrypted-uart-rs) |
| 6 | [**wasm-ai-sandbox**](https://github.com/labsfrontier/wasm-ai-sandbox) | **BlueTeam** *(AI Isolation)* | **8.8 / 10** `A+` | Pure Safe Rust (Wasm 1.0 VM) | **26** | [Preview](#tool-wasm-ai-sandbox) |
| 7 | [**zero-copy-packet-parser**](https://github.com/labsfrontier/zero-copy-packet-parser) | **BlueTeam** *(Network Defense)* | **8.7 / 10** `A+` | Rust `#![no_std]` Zero-Alloc + Criterion | **27** | [Preview](#tool-zero-copy-packet-parser) |
| 8 | [**wal-kv-store**](https://github.com/labsfrontier/wal-kv-store) | **BlueTeam** *(Resilient Systems)* | **8.4 / 10** `A` | Rust Async Tokio + CRC32 WAL | **26** | [Preview](#tool-wal-kv-store) |
| 9 | [**mcp-sys-bridge**](https://github.com/labsfrontier/mcp-sys-bridge) | **BlueTeam** *(Controlled AI Ops)* | **8.4 / 10** `A` | Rust MCP JSON-RPC 2.0 + PTY | **24** | [Preview](#tool-mcp-sys-bridge) |

---

<!-- =========================================================================
     SECTION B: PRIVATE VAULT (12 REPOS)
     You may keep this entire section as an "Available for Authorized Live Demo
     & Technical Review" showcase, OR trim/remove any individual rows below
     before switching this repository from Private to Public.
     ========================================================================= -->

## Section B — Private / NDA Technical Vault (12 Repositories — Live Demo on Request)

*Full source code, live builds, and interactive consoles for these 12 repositories are maintained in private repositories and available for authorized technical interviews, screenshare walkthroughs, or NDA evaluation.*

| # | Project | Team Tag | Power Rating | Stack | Verified Tests | Scenarios Preview |
|---:|---|---|:---:|---|---:|:---:|
| 10 | **crimson-prism** *(Private)* | **RedTeam + PurpleTeam** | **9.3 / 10** `S` | Rust + Go 1.24 + 3-Tab Purple Studio | **73** | [Preview](#tool-crimson-prism) |
| 11 | **the-god-eye** *(Private)* | **BlueTeam / PurpleTeam** *(CTI & Graph)* | **9.2 / 10** `S` | Rust + Go 1.24 + Global SVG Map Console | **66** | [Preview](#tool-the-god-eye) |
| 12 | **obsidian-nexus** *(Private)* | **PurpleTeam** *(Red + Blue Full-Stack)* | **9.1 / 10** `S` | Rust + Go 1.24 + Ratatui + Web War-Room | **59** | [Preview](#tool-obsidian-nexus) |
| 13 | **sphinx-mixnet** *(Private)* | **BlueTeam** *(OPSEC / Anonymity)* | **8.9 / 10** `A+` | Pure Safe Rust (Ristretto255 + Lioness) | **30** | [Preview](#tool-sphinx-mixnet) |
| 14 | **sigint-dsp-core** *(Private)* | **BlueTeam** *(SIGINT / RF DSP)* | **8.9 / 10** `A+` | Pure Safe Rust (FFT/STFT/AMC/EW) | **29** | [Preview](#tool-sigint-dsp-core) |
| 15 | **rv-symcheck** *(Private)* | **RedTeam / BlueTeam** *(Formal/SymExec)* | **8.8 / 10** `A+` | Pure Safe Rust (RV32I Lifter + BV Solver) | **27** | [Preview](#tool-rv-symcheck) |
| 16 | **pqxdh-ratchet** *(Private)* | **BlueTeam** *(Post-Quantum Comms)* | **8.7 / 10** `A` | Pure Safe Rust (`ML-KEM-768` + `X25519`) | **23** | [Preview](#tool-pqxdh-ratchet) |
| 17 | **stego-forensics** *(Private)* | **BlueTeam** *(DFIR / Forensics)* | **8.6 / 10** `A` | Zero-Dep Go 1.24 (`CGO_ENABLED=0`) | **31** *(43 cases)* | [Preview](#tool-stego-forensics) |
| 18 | **netprobe-sentinel** *(Private)* | **BlueTeam** *(Network Threat Hunting)* | **8.6 / 10** `A` | Zero-Dep Go 1.24 (`CGO_ENABLED=0`) | **27** *(43 cases)* | [Preview](#tool-netprobe-sentinel) |
| 19 | **elf-sentinel** *(Private)* | **BlueTeam / RedTeam** *(Binary Audit)* | **8.5 / 10** `A` | Pure Safe Rust (Zero-Unsafe ELF64) | **23** | [Preview](#tool-elf-sentinel) |
| 20 | **merkle-audit-ledger** *(Private)* | **BlueTeam** *(Audit Integrity)* | **8.5 / 10** `A` | Pure Safe Rust (RFC 6962 + BLAKE3/Ed25519) | **23** | [Preview](#tool-merkle-audit-ledger) |
| 21 | **serial-log-tui** *(Private)* | **BlueTeam** *(Telemetry Ops)* | **8.2 / 10** `A-` | Pure Safe Rust (Ratatui + PTY) | **22** | [Preview](#tool-serial-log-tui) |

---

## Operational Scenarios & Visual Previews — Part 1: Public Flagships (1–9)

<!-- TOOL: veriboot-tpm -->
<a id="tool-veriboot-tpm"></a>
### 1. veriboot-tpm — `9.9/10 S+` · BlueTeam
> **Repository:** https://github.com/labsfrontier/veriboot-tpm · **Tests:** `220/220` (`59` `#![no_std]` `tpm2-core` + `68` `firmware-audit` + `45` `veriboot-core` + `48` Go `-race`)

<details open>
<summary><strong>Visual Preview &amp; 12 Silicon-to-Cloud Hardware Assurance Scenarios + Autonomous Remediation</strong></summary>

<p align="center"><img src="assets/emblems/veriboot-tpm.jpg" alt="VeriBoot-TPM Emblem" width="760" /></p>

**Core Capabilities:** Bare-metal `#![no_std]` TPM 2.0 (`ml-kem 0.2.3` NIST FIPS 203 + `x25519-dalek`), TCG DICE layered identity (`UDS → DeviceID → CDI_0..2 → AliasKey`), persistent monotonic NV-Index counters & compound `PolicyPCR + PolicyNV` sealing, Confidential Computing (`AMD SEV-SNP` / `Intel TDX`) attestation, ACPI DMAR / PCIe ACS / Boot Guard Profile-5 auditor, Signed Canonical Firmware SBOM (`veriboot-sbom-v2`), byte-level XOR Hex-Dump Forensics, 3 Zero-Trust Admission Policy profiles (`CLASSIFIED_TOP_SECRET`, `CONFIDENTIAL_CLOUD`, `STANDARD_ENTERPRISE`), and a 5-Tab WAI-ARIA Dark-Ops Console.

**Implemented Scenarios (12 Built-In + Closed-Loop Remediation + Custom SPI Lab):**
1. **`healthy-measured-boot` (`100/100 ADMITTED`)** — Full clean measured boot chain across PCR[0..9], DICE `CDI_0..2`, PQ `ML-KEM-1024+X25519` EK activation, SEV-SNP CVM, ACPI DMAR/PCIe ACS, Boot Guard Profile-5, and verified SBOM.
2. **`evil-maid-spi-patch` (`45/100 QUARANTINED`)** — 1-byte / 1-bit SPI flash tamper on `vmlinuz-veriboot` at offset `0x40` caught by `PCR[8]`, Secure Boot signature check, `PolicyPCR` unseal denial, and byte-level `HexDiffHunk`.
3. **`rogue-unsigned-dxe` (`45/100 QUARANTINED`)** — Injected unsigned DXE module `evil_dxe_hook.efi` detected via Secure Boot enforcement, golden inventory mismatch, and `PCR[0]` divergence.
4. **`dbx-rollback-attack` (`10/100 QUARANTINED`)** — Revoked `dbx` bootloader downgrade (`VeriBootLoader.efi`) caught by UEFI `dbx` revocation hash, SVN rollback check, and `PCR[4]`.
5. **`smm-iommu-dma-breach` (`0/100 QUARANTINED`)** — 7-finding hardware breach: unlocked SMM `D_LCK` / TSEG, RWX `W^X` violation, 2× overlapping DMA regions, and high-entropy SPI flash padding implant.
6. **`eventlog-spoof-desync` (`10/100 QUARANTINED`)** — Forged TCG Event Log desynchronized from hardware `PCR[0]` replay digest + `DxeCore.efi` payload patch.
7. **`pcie-dma-acs-bypass` (`0/100 QUARANTINED`)** — Disabled ACPI DMAR & Interrupt Remapping, unmapped PCIe bus-master DMA, disabled PCIe ACS, hotplug DMA exposure, and unsigned Option-ROM.
8. **`bootguard-profile-downgrade` (`30/100 QUARANTINED`)** — Boot Guard downgraded to Profile-0 with unlocked OTP fuses + monotonic NV-Index rollback (`observed_nv_epoch 2 < min 5`).
9. **`cvm-debug-enclave-leak` (`0/100 QUARANTINED`)** — Valid VCEK-signed SEV-SNP report exposing `CVM_DEBUG_ENABLED`, stale microcode TCB, and SHA-384 launch measurement mismatch.
10. **`dice-cdi-identity-drift` (`45/100 QUARANTINED`)** — 1-bit patch in `PeiCore.efi` at `0x24` cascading across TCG DICE `CDI_0 → CDI_1 → CDI_2` and `AliasKey` identity drift.
11. **`fake-aik-mitm-spoof` (`65/100 QUARANTINED`)** — Active MitM substituting a rogue AIK, rejected cleanly by NIST FIPS 203 `ML-KEM-1024 + X25519` `MakeCredential / ActivateCredential` AAD binding.
12. **`supply-chain-multi-fault` (`0/100 QUARANTINED`)** — Multi-layer supply-chain compromise (`NvmeOpRom.efi` unsigned patch, high-entropy padding, EPT/IOMMU overlap, PCIe unsigned OpROM, stale CVM TCB).
13. **16-Node 4-Zone Fleet + Closed-Loop Autonomous Remediation (`remediate-demo`)** — Audits `enclave-01..16` across `DC-EAST`, `DC-WEST`, `AIRGAP-EU`, `SAT-OT-EDGE` (`5/16 → 16/16 ADMITTED`, `11/16 → 0/16 QUARANTINED`, `16/16` PQ sessions provisioned, `345.88 att/s` concurrent `crypto/rand` stress with `0` false admissions).

</details>

<!-- TOOL: hyperion-forge -->
<a id="tool-hyperion-forge"></a>
### 2. hyperion-forge — `9.7/10 S+` · RedTeam / PurpleTeam
> **Repository:** https://github.com/labsfrontier/hyperion-forge · **Tests:** `117/117` (Rust 3-crate + Go `-race`)

<details>
<summary><strong>Visual Preview &amp; Frontier Fuzzing, Universal Decompiler &amp; Stress Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/hyperion-forge.jpg" alt="Hyperion-Forge Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Comparative Frontier Fuzzing Arena (`qa-fuzzer`)** — UCB1 multi-armed bandit scheduler + grammar/structure-aware mutations + edge-coverage energy scheduling benchmarked head-to-head against baseline random/naive fuzzers with live SVG coverage curves.
2. **Universal Multi-ISA Binary Lifting & MBA Deobfuscation (`universal-decompiler`)** — Lifts obfuscated bytecode/Wasm/machine targets into SSA IR, recovers Dominator Trees & structured CFGs with **0 `goto`s**, and algebraically simplifies Mixed Boolean-Arithmetic (MBA) expressions (`wasm_mba_checksum`) into verified equivalent Pseudo-Rust and Pseudo-C.
3. **Deterministic Crash Triage & Deduplication** — Classifies crash root causes, computes stable crash fingerprints, and minimizes reproducing inputs deterministically.
4. **8-Worker Go→Rust Concurrent Decompilation Stress Suite** — Sustained `3,700+ decompilations/sec` with `100%` semantic equivalence checks and embedded 3-tab Dark-Ops Web Studio (Fuzzer Curves/UCB1, Decompiler Studio, Live CFG & DomTree SVG).

</details>

<!-- TOOL: pq-horizon -->
<a id="tool-pq-horizon"></a>
### 3. pq-horizon — `9.5/10 S+` · BlueTeam
> **Repository:** https://github.com/labsfrontier/pq-horizon · **Tests:** `92/92` (Pure Safe Rust 4-crate Workspace)

<details>
<summary><strong>Visual Preview &amp; 5-Stage Frontier Post-Quantum Cryptography Ceremony Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/pq-horizon.jpg" alt="PQ-Horizon Emblem" width="760" /></p>

**Implemented Scenarios (5-Stage Unified Ceremony + Standalone Evaluators):**
1. **QC-MDPC Code-Based Post-Quantum KEM (`pq-primitives::qcmdpc`)** — Key generation, encapsulation, and BGF/Fujisaki-Okamoto IND-CCA2 decapsulation over $\mathbb{F}_2[x]/(x^{1019}-1)$ (Sophie Germain prime $r=1019$, weight $d=19$, errors $t=18$).
2. **Multi-Assumption Defense-in-Depth Cascade AEAD** — Combines independent hardness assumptions (code-based KEM + lattice/classical) into cascaded authenticated encryption sealing downstream payloads.
3. **RLWE / BFV-Style Fully Homomorphic Encryption (`pq-fhe`)** — Negacyclic Cooley–Tukey/Gentleman–Sande NTT with 2-prime CRT `i128` lifting evaluating encrypted arithmetic circuits without decryption (`fhe-eval`).
4. **Post-Quantum Zero-Knowledge Proofs (`pq-zkp`)** — IKOS / ZKBoo 3-party MPC-in-the-Head proofs over Mersenne-61 ($p = 2^{61}-1$) plus hash-based range proofs (`zkp-prove`, `range-prove`).
5. **Stateful Hash-Based XMSS + Ed25519 Hybrid Attestation** — Signs the full cryptographic transcript with quantum-safe XMSS + classical Ed25519 and verifies tampering resistance end-to-end.

</details>

<!-- TOOL: silicon-sca -->
<a id="tool-silicon-sca"></a>
### 4. silicon-sca — `9.0/10 A+` · RedTeam / BlueTeam
> **Repository:** https://github.com/labsfrontier/silicon-sca · **Tests:** `29/29` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; 5-Stage Hardware Side-Channel Assurance Lab Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/silicon-sca.jpg" alt="Silicon-SCA Emblem" width="760" /></p>

**Implemented Scenarios (`demo --seed 2026`):**
1. **ISO/IEC 17825 Non-Specific Fixed-vs-Random TVLA (Welch's $t$-Test)** — Flags unprotected FIPS-197 AES-128 (`peak |t| = 24.14 > 4.5` across 13 leaking cycles → `FAIL`) while certifying 1st-order Boolean-masked AES-128 (`peak |t| = 2.99`, `0` leaking cycles → `PASS`) with terminal ASCII scope plots.
2. **FWHT-Accelerated 1st-Order CPA Key Recovery** — Recovers all 16/16 AES-128 key bytes (`PGE Rank = 0`, `peak |r| ≈ 0.70–0.76`) from noisy power traces (`N=300, sigma=1.5`).
3. **Clock-Jitter Cross-Correlation Resynchronization & 2nd-Order Bivariate CPA** — Re-aligns `±4`-cycle jittered traces via cross-correlation and verifies 1st-order Boolean masking (`0/16` bytes, `GE = 105.63 bits`) vs centered-product 2nd-order leakage audit.
4. **Piret–Quisquater Algebraic Penultimate-Round DFA** — Recovers AES round keys from fault-injected ciphertexts and validates dual-redundancy fault countermeasures.
5. **FIPS 140-3 / ISO 17825 Executive Verdict Matrix** — Emits human-readable and JSON hardware cryptographic compliance reports + CSV trace analysis CLI.

</details>

<!-- TOOL: encrypted-uart-rs -->
<a id="tool-encrypted-uart-rs"></a>
### 5. encrypted-uart-rs — `8.8/10 A+` · BlueTeam
> **Repository:** https://github.com/labsfrontier/encrypted-uart-rs · **Tests:** `30/30` (`#![no_std]` + Wokwi ESP32-C3)

<details>
<summary><strong>Visual Preview &amp; Bare-Metal Embedded Protocol &amp; Wokwi Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/encrypted-uart-rs.jpg" alt="Encrypted-UART-RS Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Authenticated Zero-Allocation UART/SPI Telemetry** — Monotonic `u64` counter + RFC 8439 ChaCha20-Poly1305 with 14-byte AAD + IEEE 802.3 CRC-32 + COBS `0x00` delimiter framing over `embedded-io` UART and SPI traits.
2. **Active MitM Ciphertext Tampering with Forged Valid CRC-32** — Demonstrates CRC-32 alone cannot stop an attacker, while Poly1305 MAC authentication deterministically rejects the modified frame before delivery.
3. **Captured-Frame Replay Attack Rejection** — Strictly monotonic `ReplayProtector` (`seq > last`) drops replayed encrypted frames immediately.
4. **Corrupted Serial Bus Line Noise & COBS Resynchronization** — Streaming decoder recovers cleanly on the next `0x00` delimiter with zero heap allocation.
5. **Browser-Runnable Wokwi Virtual ESP32-C3 Firmware** — Ships with `diagram.json` + `wokwi.toml` for 100% digital hardware execution without physical bench boards.

</details>

<!-- TOOL: wasm-ai-sandbox -->
<a id="tool-wasm-ai-sandbox"></a>
### 6. wasm-ai-sandbox — `8.8/10 A+` · BlueTeam
> **Repository:** https://github.com/labsfrontier/wasm-ai-sandbox · **Tests:** `26/26` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; 8-Scenario Untrusted AI Code Containment Audit</strong></summary>

<p align="center"><img src="assets/emblems/wasm-ai-sandbox.jpg" alt="Wasm-AI-Sandbox Emblem" width="760" /></p>

**Implemented Scenarios (`cargo run -- demo` — 8 Bundled Isolation Audits):**
1. **Benign Compute & Capability-Scoped `env::host_log`** — Permits strictly allowlisted logging with zero WASI, filesystem, network, or environment variable ambient authority.
2. **Infinite Loop CPU DoS (`FuelExhausted`)** — Deterministic instruction fuel metering halts runaway AI-generated loops instantly.
3. **Wall-Clock Epoch Timeout Interruption** — Enforces hard execution deadline even under worst-case instruction mixes.
4. **Linear Memory Exhaustion & `memory.grow` Abuse** — Preflight and runtime page caps block memory bomb allocations.
5. **Out-of-Bounds / Integer-Wrap Memory Read-Write (`MemoryOutOfBounds`)** — Checked `base + offset + len` bounds checks prevent sandbox escapes.
6. **Deep Recursion Stack Overflow** — Strict call-stack and value-stack depth caps trap stack exhaustion cleanly.
7. **Unauthorized Host Import Escape Attempt** — Static capability linker rejects any undeclared host syscall/import prior to instantiation.
8. **Malformed Binary / LEB128 / S-Expression Parser DoS** — Built-in `.wat` assembler and `\0asm v1` binary decoder reject malformed headers and excessive nesting safely.

</details>

<!-- TOOL: zero-copy-packet-parser -->
<a id="tool-zero-copy-packet-parser"></a>
### 7. zero-copy-packet-parser — `8.7/10 A+` · BlueTeam
> **Repository:** https://github.com/labsfrontier/zero-copy-packet-parser · **Tests:** `27/27` (`#![no_std]` Zero-Alloc)

<details>
<summary><strong>Visual Preview &amp; Wire-Speed Zero-Copy Routing &amp; Benchmark Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/zero-copy-packet-parser.jpg" alt="Zero-Copy-Packet-Parser Emblem" width="760" /></p>

**Implemented Scenarios & Verified Criterion Benchmarks:**
1. **Zero-Allocation Lifetime-Bound Parsing (`PacketView<'a>` & `TlvIter<'a>`)** — Borrows every header, TLV extension, and payload slice directly from `&'a [u8]` with a runtime global-allocator proof confirming **0 heap allocations**.
2. **Header Peek Throughput** — `2.0 ns/pkt` (`498.33 Mpps`, `29.70 GiB/s` on 64 B frames).
3. **Full CRC-32 Validation + 3-TLV Parse + 8-Rule Deterministic `Router`** — `120.4 ns/pkt` (`8.30 Mpps` on 256 B frames); `route_stream` 64-packet batch at `8.86 Mpps` (`2.11 GiB/s`).
4. **Adversarial Frame Fuzz/Edge Handling** — Clean typed errors (zero `unwrap`/`panic`) on truncated frames, invalid magic/version, CRC mismatch, malformed TLV lengths, and buffer exhaustion.

</details>

<!-- TOOL: wal-kv-store -->
<a id="tool-wal-kv-store"></a>
### 8. wal-kv-store — `8.4/10 A` · BlueTeam
> **Repository:** https://github.com/labsfrontier/wal-kv-store · **Tests:** `26/26` (Rust Async Tokio)

<details>
<summary><strong>Visual Preview &amp; 5-Stage Crash Recovery, Compaction &amp; Async Concurrency Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/wal-kv-store.jpg" alt="WAL-KV-Store Emblem" width="760" /></p>

**Implemented Scenarios (`5-Stage Live Demo` + Async TCP Server):**
1. **Durable Write-Ahead Logging (`SET` / `DEL`)** — Append-only binary WAL frames sealed with IEEE CRC-32 checksums before updating the `Arc<RwLock<...>>` in-memory index.
2. **Simulated Power-Loss Crash & Deterministic Replay** — Reconstructs exact committed state from disk after abrupt restart.
3. **Torn-Write / Corrupted Tail Frame Recovery** — Detects partial or bit-flipped WAL tail records via CRC-32 verification and safely truncates/recovers without data corruption.
4. **Atomic Online WAL Compaction** — Snapshots live keys into `*.compact.tmp`, `fsync`s file + parent directory, and atomically swaps active WAL to reclaim tombstone bloat.
5. **Multi-Client Async Tokio TCP Server** — Concurrent client sessions executing text/line protocol operations with graceful shutdown.

</details>

<!-- TOOL: mcp-sys-bridge -->
<a id="tool-mcp-sys-bridge"></a>
### 9. mcp-sys-bridge — `8.4/10 A` · BlueTeam
> **Repository:** https://github.com/labsfrontier/mcp-sys-bridge · **Tests:** `24/24` (Rust MCP + Tokio)

<details>
<summary><strong>Visual Preview &amp; AI-Agent Safe Diagnostics, Telemetry &amp; Virtual PTY Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/mcp-sys-bridge.jpg" alt="MCP-Sys-Bridge Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Dual-Transport MCP JSON-RPC 2.0 Server (`stdio` & `HTTP/SSE`)** — Full MCP lifecycle (`initialize`, `tools/list`, `tools/call`, `resources/list`, `resources/read`) with bounded body limits.
2. **Allowlisted Read-Only System Diagnostics** — Safe structured inspection of host metrics without arbitrary shell command execution.
3. **Real-Time Ring-Buffer Structured Log Streaming** — Filterable severity/query telemetry ring capped against memory exhaustion (`MAX_LOG_QUERY_LIMIT`).
4. **Virtual Serial PTY Controller** — Communicates with a simulated UART/PTY hardware device directly over MCP tool invocations with zero physical hardware required.

</details>

---

<!-- =========================================================================
     PART 2: PRIVATE VAULT SCENARIO PREVIEWS (10-21)
     You can delete any individual <!-- TOOL: ... --> block below before
     making this repository Public.
     ========================================================================= -->

## Operational Scenarios & Visual Previews — Part 2: Private Vault (10–21)

<!-- TOOL: crimson-prism -->
<a id="tool-crimson-prism"></a>
### 10. crimson-prism — `9.3/10 S` · RedTeam + PurpleTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `73/73` (Rust + Go `-race`)

<details>
<summary><strong>Visual Preview &amp; Adversary Emulation, Nash Game Theory &amp; Sigma Auto-Hardening Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/crimson-prism.jpg" alt="Crimson-Prism Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Executive Red–Purple Exercise & MITRE ATT&CK Coverage Audit** — Simulates multi-stage adversary TTP chains and measures exact baseline vs post-hardening detection gaps.
2. **Nash Equilibrium Attack-Defense Graph Solver** — Computes optimal defender sensor allocation across enterprise attack graphs with interactive SVG graph visualization.
3. **Autonomous Sigma Rule Synthesis & Mutation Hardening** — Mutates evasion variants against detection rules, synthesizes hardened Sigma YAML rules automatically, and verifies `0.00%` false-positive rate under Go→Rust stress testing.
4. **10,000-Run Monte Carlo Risk ROI & ATT&CK Navigator v4.5 Export** — Quantifies defense investment impact and exports dark-ops reports + Navigator JSON bundles via a 3-Tab Web Studio.

</details>

<!-- TOOL: the-god-eye -->
<a id="tool-the-god-eye"></a>
### 11. the-god-eye — `9.2/10 S` · BlueTeam / PurpleTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `66/66` (Rust + Go `-race`)

<details>
<summary><strong>Visual Preview &amp; 6-Theater Global Telemetry Fusion &amp; Attribution Graph Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/the-god-eye.jpg" alt="The God Eye Emblem" width="760" /></p>

**Implemented Scenarios (`fusion-demo --stress --seed 2026`):**
1. **6-Theater Concurrent Global Sensor Fabric** — Streams telemetry across `NA-EAST`, `EU-CENTRAL`, `EU-EAST`, `APAC-TOKYO`, `ME-GULF`, and `ARCTIC-SAT` into the Rust correlation core.
2. **Real-Time Knowledge Graph & Threat Attribution Engine** — Links indicators, anomalous flows, and campaign clusters into scored attribution verdicts with confidence metrics.
3. **Embedded Pure-SVG `1000×500` World Command Map Console** — Zero-CDN, XSS-free real-time geospatial HUD plotting active alerts, graph links, and theater health.
4. **Concurrent Go→Rust Burst Stress Certification** — Verifies sustained multi-sensor ingestion throughput and zero data races under `-race`.

</details>

<!-- TOOL: obsidian-nexus -->
<a id="tool-obsidian-nexus"></a>
### 12. obsidian-nexus — `9.1/10 S` · PurpleTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `59/59` (Rust + Go `-race`)

<details>
<summary><strong>Visual Preview &amp; Closed-Loop Red/Blue/Purple War-Game &amp; Posture Hardening Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/obsidian-nexus.jpg" alt="Obsidian-Nexus Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Closed-Loop Purple-Team War-Game (`Baseline → Hardening → Re-Test`)** — Runs multi-tactic adversary chains (`T1190`, `T1059`, `T1558`, `T1562`, `T1021`, `T1071`, `T1048`), applies defensive controls, and proves measurable transition from `MISSED` → `PREVENTED`.
2. **Dual Command Interfaces (Native Ratatui Terminal War-Room + `960×440` SVG Web War-Room)** — Simultaneous CLI/TUI and strict-CSP browser operational visibility.
3. **Executive After-Action Reporting (`ASCII | Markdown | JSON | Dark-Ops HTML`)** — Generates structured MITRE ATT&CK rollup matrices and quantified posture deltas.

</details>

<!-- TOOL: sphinx-mixnet -->
<a id="tool-sphinx-mixnet"></a>
### 13. sphinx-mixnet — `8.9/10 A+` · BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `30/30` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; Constant-Size Sphinx Onion Routing &amp; Loopix Traffic-Analysis Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/sphinx-mixnet.jpg" alt="Sphinx-Mixnet Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Bitwise-Indistinguishable `1,408`-Byte Sphinx Packet Peeling** — Ristretto255 associative per-hop blinding + 320 B layered header + HMAC-SHA256 MAC + 4-round Lioness SPRP payload peeling across multi-hop mix routes.
2. **Constant-Time Replay Protection (`SphinxError::ReplayDetected`)** — Verifies MAC in constant time (`subtle::ConstantTimeEq`) prior to replay-tag cache mutation, preventing active tagging and replay attacks.
3. **Single-Use Reply Blocks (SURBs)** — Enables anonymous bi-directional replies without revealing sender identity to the responder.
4. **Loopix Poisson Mixing + Cover Traffic & Bayesian Global Passive Adversary (GPA) Evaluator** — Quantifies sender-receiver unlinkability against a global network observer.

</details>

<!-- TOOL: sigint-dsp-core -->
<a id="tool-sigint-dsp-core"></a>
### 14. sigint-dsp-core — `8.9/10 A+` · BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `29/29` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; 5-Stage RF/IQ Spectral Analysis, AMC &amp; EW Jamming Detection Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/sigint-dsp-core.jpg" alt="SIGINT-DSP-Core Emblem" width="760" /></p>

**Implemented Scenarios (`5-Stage SIGINT DSP Lab`):**
1. **Cooley–Tukey Radix-2 FFT/IFFT & Welch PSD Calibration** — Verified `< 1e-9` error against naive DFT with Parseval energy conservation, Hann/Hamming/Blackman-Harris windows, and terminal ASCII Welch PSD + STFT waterfall charts.
2. **AWGN Baseband Modems (BPSK, Gray-Coded QPSK, BFSK & FHSS)** — Coherent matched-filter demodulation with carrier phase synchronization and STFT frequency-hop tracking.
3. **Higher-Order Cumulant Automatic Modulation Classification (AMC)** — Classifies unknown baseband signals directly from noisy IQ captures.
4. **Electronic-Warfare (EW) RF Jamming Detection** — Distinguishes barrage, tone, and sweep jamming anomalies over GNU Radio `.cf32` IQ streams.

</details>

<!-- TOOL: rv-symcheck -->
<a id="tool-rv-symcheck"></a>
### 15. rv-symcheck — `8.8/10 A+` · RedTeam / BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `27/27` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; RISC-V RV32I Symbolic Execution, Dual-Taint &amp; Constant-Time Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/rv-symcheck.jpg" alt="RV-Symcheck Emblem" width="760" /></p>

**Implemented Scenarios (`rv-symcheck demo`):**
1. **RV32I Binary Lifting, CFG & Dominator Recovery** — Decodes full RV32I instruction set, recovers basic blocks, dominators, loop back-edges, and renders ASCII CFGs.
2. **Dual-Taint Lattice (`Attacker × Secret`) Path-Sensitive Execution** — Built-in bit-vector algebraic DAG constraint solver tracks attacker-controlled memory/control-flow corruptions and secret data leaks with loop-unroll DoS bounds.
3. **Cryptographic Constant-Time Verification** — Proves whether secret-dependent branches or secret-indexed memory loads exist in compiled RV32I routines.

</details>

<!-- TOOL: pqxdh-ratchet -->
<a id="tool-pqxdh-ratchet"></a>
### 16. pqxdh-ratchet — `8.7/10 A` · BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `23/23` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; Hybrid Post-Quantum Handshake, Double Ratchet &amp; Shamir Backup Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/pqxdh-ratchet.jpg" alt="PQXDH-Ratchet Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Hybrid Post-Quantum PQXDH Handshake (`ML-KEM-768` + `X25519` + `Ed25519`)** — Mutual transcript-bound signatures defeat Harvest-Now-Decrypt-Later quantum adversaries and active PQ downgrade MitM attacks.
2. **Forward-Secret & Post-Compromise-Healing Double Ratchet** — Asynchronous DH ratchet turns heal after endpoint RAM compromise; strict `MAX_SKIP=64` / `MAX_SKIP_TOTAL=256` prevents skipped-key memory exhaustion DoS; header AAD tamper triggers atomic rollback.
3. **Verifiable $t$-of-$n$ Shamir Secret Sharing over $GF(2^8)$** — Constant-time field arithmetic + share commitments reject tampered recovery shares; `ZeroizeOnDrop` wipes every secret in memory.

</details>

<!-- TOOL: stego-forensics -->
<a id="tool-stego-forensics"></a>
### 17. stego-forensics — `8.6/10 A` · BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `31` top-level / `43` cases (Pure Go `-race`)

<details>
<summary><strong>Visual Preview &amp; Multi-Modal Steganalysis &amp; Polyglot Media Carving Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/stego-forensics.jpg" alt="Stego-Forensics Emblem" width="760" /></p>

**Implemented Scenarios (`synthetic-forensic-corpus` — 6-Artifact Concurrent Pipeline):**
1. **Westfeld–Pfitzmann Chi-Square ($\chi^2$) Pair-of-Values Attack** — Detects sequential and partial LSB payload embedding in lossless images.
2. **Fridrich–Goljan RS (Regular–Singular) Steganalysis** — Estimates hidden payload embedding rate ($\hat{p}$) across pixel groups to expose scattered LSB steganography.
3. **16-Bit PCM WAV Audio LSB Analysis** — Flags hidden binary channels concealed inside uncompressed audio captures.
4. **Polyglot & Trailing-Payload Container Carving** — Extracts appended ZIP/ELF/secondary payloads hidden past image EOF markers with zero CGo and zero external dependencies.

</details>

<!-- TOOL: netprobe-sentinel -->
<a id="tool-netprobe-sentinel"></a>
### 18. netprobe-sentinel — `8.6/10 A` · BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `27` top-level / `43` cases (Pure Go `-race`)

<details>
<summary><strong>Visual Preview &amp; Deep Packet Inspection, JA3, C2 Beaconing &amp; Adversarial PCAP Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/netprobe-sentinel.jpg" alt="Netprobe-Sentinel Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **DNS Tunneling & High-Entropy Subdomain Exfiltration Detection** — Flags encoded data exfiltration over long/high-entropy DNS queries.
2. **Statistical C2 Beaconing Analysis** — Identifies periodic callback jitter profiles across outbound network flows.
3. **Exact Salesforce JA3 TLS ClientHello Fingerprinting** — Computes exact MD5 JA3 hashes from raw TLS handshakes to match known malware/C2 profiles.
4. **Stealth TCP SYN Port Scan & Horizontal Sweep Detection** — Correlates half-open probe bursts across ports and subnets.
5. **Adversarial Malformed-PCAP Hardening** — Survives hostile `incl_len = 0x7FFFFFFF` OOM traps (hard 256 KiB cap), DNS compression-pointer infinite loops (max 16 jumps), invalid IPv4 `IHL`, and byte-by-byte truncated TLS records cleanly.

</details>

<!-- TOOL: elf-sentinel -->
<a id="tool-elf-sentinel"></a>
### 19. elf-sentinel — `8.5/10 A` · BlueTeam / RedTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `23/23` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; Zero-Unsafe ELF64 Binary Hardening &amp; Packed Implant Triage Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/elf-sentinel.jpg" alt="ELF-Sentinel Emblem" width="760" /></p>

**Implemented Scenarios (`elf-sentinel demo` & Live System Scan):**
1. **8-Control Binary Hardening Matrix** — Scores PIE/ASLR, NX Stack (`PT_GNU_STACK`), Full/Partial RELRO, Stack Canaries, `W^X` (flags any `RWX` load segment as `CRITICAL`), `e_entry` outside `.text`, insecure `RPATH`/`RUNPATH` (`/tmp`, `/dev/shm`), and per-section Shannon entropy (`CompressedOrPacked >= 7.0`).
2. **Synthetic Packed Implant Detection (`packed_implant_sim.elf`)** — Flags anomalous sectionless RWX/packed binaries + custom JSON YARA-style rule matching & IOC extraction.
3. **Live OS Binary & Self-Scan Audit (`elf-sentinel scan /bin/ls`)** — Audits real Linux ELF64 binaries and verifies its own compiled binary posture.

</details>

<!-- TOOL: merkle-audit-ledger -->
<a id="tool-merkle-audit-ledger"></a>
### 20. merkle-audit-ledger — `8.5/10 A` · BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `23/23` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; RFC 6962 Tamper-Evident Audit Log &amp; Split-View Attack Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/merkle-audit-ledger.jpg" alt="Merkle-Audit-Ledger Emblem" width="760" /></p>

**Implemented Scenarios (7 Cryptographic Tamper Diagnostics):**
1. **1-Byte Historical Tamper (`dba-svc-account → dba-svc-accounX`)** — BLAKE3 leaf avalanche invalidates every ancestor hash up to the Ed25519 Signed Tree Head (STH).
2. **Silent Entry Deletion & Sequence Renumbering** — Caught via canonical sequence commitments, signed `tree_size`, and Merkle root mismatch.
3. **Split-View / History Rewrite Attack** — Caught by stateless `O(log N)` RFC 6962 consistency proofs (`size=3 → size=7`), even if an adversary compromises the signing key after checkpoint distribution.
4. **Second-Preimage & Field-Boundary Confusion Defense** — Strict `0x00` leaf / `0x01` node domain separation and explicit big-endian length framing eliminate structural forgery.

</details>

<!-- TOOL: serial-log-tui -->
<a id="tool-serial-log-tui"></a>
### 21. serial-log-tui — `8.2/10 A-` · BlueTeam *(Private)*
> **Status:** Private Repository (`Available for Authorized Live Demo / NDA`) · **Tests:** `22/22` (Pure Safe Rust)

<details>
<summary><strong>Visual Preview &amp; Interactive Ratatui Serial/PTY Dashboard &amp; Headless CI Scenarios</strong></summary>

<p align="center"><img src="assets/emblems/serial-log-tui.jpg" alt="Serial-Log-TUI Emblem" width="760" /></p>

**Implemented Scenarios:**
1. **Interactive Ratatui Live Telemetry Dashboard** — Real-time regex filtering (`/`), 5-level severity thresholds (`TRACE`–`ERROR`), buffered pause/resume (`Space`), and keyboard navigation over hardware or simulated serial ports.
2. **Built-In Linux PTY Virtual Serial Simulator** — Generates realistic structured device streams for zero-hardware demos and testing.
3. **Scriptable Headless CLI Analyzer** — Pipes live or captured serial logs directly in CI pipelines with structured JSON/summary diagnostics.

</details>

---

## License & Authorized Evaluation Notice

**Proprietary Source-Available License — Strict Security & Evaluation Only (All Rights Reserved).**  
Copyright © 2026 **LIMITLESS (Barbu Mario-Mihael)**.

All repositories in this portfolio are made available strictly for authorized technical evaluation, recruitment review, and defensive security inspection. Modification, derivative works, redistribution, commercial exploitation, SaaS hosting, or resale without prior explicit written consent signed by **LIMITLESS (Barbu Mario-Mihael)** is strictly prohibited. See [LICENSE](LICENSE).
