# Chainflip libzmq Exploit — Technical Proof

## 1. Chainflip's libzmq Dependency

Chainflip's `chainflip-backend` repository (https://github.com/chainflip-io/chainflip-backend) declares in its workspace `Cargo.toml`:

```toml
zmq = { git = "https://github.com/chainflip-io/rust-zmq.git", tag = "chainflip-v0.9.2+2" }
```

This is Chainflip's own fork of the `rust-zmq` crate, which provides Rust bindings to **libzmq** (the C ZeroMQ library). The `zmq-sys` crate within this fork links against libzmq at build time.

The `engine/p2p` crate in `chainflip-backend` handles validator peer-to-peer communication — this is the component that uses ZeroMQ for inter-validator messaging.

## 2. The Vulnerable libzmq Version — EXACTLY 4.3.2

Chainflip's fork (tag `chainflip-v0.9.2+2`) depends on `zmq-sys` version 0.11.0 with a vendored libzmq compiled from the `zeromq-src` crate version **`0.1.10+4.3.2`**, which bundles **libzmq 4.3.2 source code**.

Source: `zeromq-src/Cargo.toml` at tag `chainflip-v0.9.2+2`:
```
[package]
name = "zeromq-src"
version = "0.1.10+4.3.2"
```

This means Chainflip was running **libzmq 4.3.2** — the exact version that is **vulnerable** to the stream_engine use-after-free (#3594), which was only fixed in libzmq 4.3.3.

The `zeromq-src` crate compiles libzmq from source at build time via the `vendored` feature flag in `zmq-sys`:
```toml
zeromq-src = { version = "0.1.10", path = "../zeromq-src", optional = true }
```

Source: https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/zeromq-src/Cargo.toml
Source: https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/zmq-sys/Cargo.toml

## 3. The Use-After-Free Vulnerability

libzmq **PR #3594**: "stream_engine use after free due to concurrent heartbeats"
- PR: https://github.com/zeromq/libzmq/pull/3594
- **There is no separate GitHub issue** — on GitHub, issues and PRs share the same number space, so #3594 is exclusively a PR
- Author: mancasg
- Merged by: bluca
- Merged date: July 24, 2019
- Released in: libzmq 4.3.3 (September 7, 2020)
- Solution: "Don't allow concurrent heartbeat timers"

This is a **use-after-free** in the stream engine, triggered by concurrent heartbeat processing. A remote peer could exploit this to achieve code execution in the libzmq-using process.

**No CVE was assigned.** The libzmq 4.3.3 release notes list it only as "Fixed #3594" referencing the PR number — there is no CVE ID and no GHSA security advisory for this specific bug.

## 4. Chainflip's Claims vs. Reality

Chainflip's Incident Report Part 2 (https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-2) states:

> "The entry point was the software used for validators' peer-to-peer communication, which is built on ZeroMQ (libzmq)... exploited a use-after-free flaw in libzmq to run code inside validator processes and copied vault key shares."

> "The flaw is corrected in libzmq 4.3.3 and later. Every active validator now runs a release built on libzmq 4.3.4."

**Verification:**
- ✅ Chainflip uses libzmq via their rust-zmq fork in engine/p2p
- ✅ libzmq #3594 (use-after-free) was fixed in 4.3.3 (released Sept 2020)
- ✅ Chainflip was running **libzmq 4.3.2** (confirmed by zeromq-src crate version `0.1.10+4.3.2`)
- ✅ Chainflip patched to 4.3.4 after the attack
- ❌ PR #3594 has NO CVE identifier — no separate GitHub issue exists; only the PR
- ❌ No public exploit PoC for #3594 exists on GitHub

## 5. Attack Timeline (from Chainflip reports)

| Time (UTC) | Event |
|------------|-------|
| 20 Nov 11:00:18 | Attacker registers as validator (20,500 FLIP stake) |
| 20 Nov 11:07:06 | Attacker registers P2P identity; validators accept connections |
| 21 Nov 06:41:01 | 122.86 BTC stolen from Bitcoin vault |
| 21 Nov 07:10:59 | 520.22 ETH, 3.25M USDC, 758,141 USDT stolen from Ethereum vault |
| 21 Nov 08:14:54 | Forced key rotation executes |
| 21 Nov 17:06 | Patched release (libzmq 4.3.4) distributed to validators |
| 22 Nov 11:24:48 | Second key rotation completes |
| 23 Nov 11:31 | All validators running patched release |

**Total stolen: ~$12.6M** (133.34 BTC + 520.22 ETH + 3.25M USDC + 758,141 USDT)

## 6. Exploit PoC Availability on GitHub

**No public exploit PoC exists for PR #3594 (stream_engine use-after-free).**

Extensive GitHub code and repository searches confirm:

| Search Type | Query | Result |
|-------------|-------|--------|
| Code search | "stream_engine use after free" | Only NEWS files referencing the fix, no exploit code |
| Code search | "libzmq use-after-free" | Only Chainflip RCA documentation, no exploit code |
| Code search | "concurrent heartbeats" | Only unrelated heartbeat code in other projects |
| Repo search | "libzmq exploit" | No results |
| Repo search | "zeromq RCE" | No results |

The only public libzmq exploit PoC on GitHub is for a **different vulnerability**:

| Vulnerability | Tracker | CVE | PoC Available? |
|--------------|---------|-----|----------------|
| Pointer overflow in v2_decoder_t::size_ready() | Issue #3351 | **CVE-2019-6250** | ✅ Yes - full C++ RCE PoC in the issue by Guido Vranken |
| stream_engine use-after-free (concurrent heartbeats) | PR #3594 | **None** | ❌ No - no PoC found anywhere |

Issue #3351 (CVE-2019-6250) was fixed in libzmq **4.3.1** (January 2019). Chainflip was running **4.3.2** — past this fix — so they were NOT vulnerable to CVE-2019-6250. They were vulnerable to #3594, for which **no public PoC exists**.

**Conclusion: The Chainflip attacker likely developed their own exploit for the #3594 stream_engine use-after-free, as no public PoC was available.** Chainflip's own incident report Part 2 states they "have not yet confirmed the entire exploit chain with full confidence."

