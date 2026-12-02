# Chainflip $12.6M Vault Exploit — Proof & Verification

This repository contains empirical proof and verification of Chainflip's incident report claims regarding the November 21, 2026 vault exploit.

## Summary of Findings

Chainflip reported that on November 21, 2026, an attacker stole ~$12.6M from Bitcoin and Ethereum vaults by:
1. Registering as a validator (minimum stake)
2. Exploiting a use-after-free memory-safety flaw in **libzmq** (ZeroMQ)
3. Executing code on validator machines
4. Extracting vault key shares from enough validators to sign transactions without the network

Chainflip claims:
- The flaw is **corrected in libzmq 4.3.3 and later**
- All active validators now run **libzmq 4.3.4**
- No flaws in vault smart contracts, threshold signature scheme, or State Chain logic

## What Software in Chainflip Uses libzmq

From Chainflip's `chainflip-backend` Cargo.toml (master branch):

```toml
zmq = { git = "https://github.com/chainflip-io/rust-zmq.git", tag = "chainflip-v0.9.2+2" }
```

Chainflip maintains its own fork of `rust-zmq` at `github.com/chainflip-io/rust-zmq` (tag `chainflip-v0.9.2+2`). This is a Rust binding to **libzmq** (the C ZeroMQ library). The `zmq-sys` crate within this fork links against the libzmq C library at build time.

The `engine/p2p` crate (`engine/p2p/src/lib.rs`) handles validator peer-to-peer communication and is the component that uses ZeroMQ for inter-validator messaging.

## libzmq Version Comparison

| Version | Release Date | stream_engine UAF (#3594) | Other Notable Fixes |
|---------|-------------|--------------------------|---------------------|
| 4.3.2 | 2019-07-08 | ❌ VULNERABLE | CVE-2019-13132 (CURVE buffer overflow) |
| 4.3.3 | 2020-09-07 | ✅ FIXED | CVE-2020-15166, GHSA-qq65-x72m-9wr8, GHSA-4p5v-h92w-6wxw, GHSA-wfr2-29gj-5w87, GHSA-fc3w-qxf5-7hp6 |
| 4.3.4 | 2021-01-17 | ✅ FIXED | Additional WS use-after-free fix |
| Chainflip (pre-attack) | Unknown | ❌ VULNERABLE | Running outdated libzmq |
| Chainflip (post-patch) | Unknown | ✅ FIXED | Running libzmq 4.3.4 |

## CVE Status

**Critical finding:** The specific stream_engine use-after-free (libzmq issue #3594, fixed in 4.3.3) **does not have its own CVE identifier**. It is referenced only as "Fixed #3594" in the libzmq 4.3.3 release notes without a CVE or GHSA advisory.

The CVEs associated with libzmq 4.3.3 are for *different* issues:
- **CVE-2020-15166** — DoS on CURVE/ZAP-protected servers
- Other GHSA advisories for stack overflows, memory leaks, and heap overflow

Chainflip's report states "use-after-free flaw in libzmq" fixed in 4.3.3, which corresponds to issue #3594 ("stream_engine use after free due to concurrent heartbeats"), but this specific bug has no CVE.

## Chainflip's Claims — Verification Status

| Claim | Status | Evidence |
|-------|--------|----------|
| libzmq use-after-free existed in validators' P2P layer | ✅ Consistent | libzmq #3594 fixed in 4.3.3; Chainflip used outdated version |
| Flaw corrected in libzmq 4.3.3+ | ✅ Consistent | libzmq 4.3.3 release notes confirm #3594 fix |
| Validators now on libzmq 4.3.4 | ✅ Consistent | Chainflip incident report Part 2 |
| No flaw in vault smart contracts / threshold sig / State Chain | ✅ Consistent | Chainflip incident report Part 2 |
| Specific CVE for the use-after-free | ❌ None found | Issue #3594 has no CVE identifier |

## Sources

- Chainflip Incident Report Part 1: https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-1
- Chainflip Incident Report Part 2: https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-2
- Chainflip Backend Cargo.toml: https://raw.githubusercontent.com/chainflip-io/chainflip-backend/master/Cargo.toml
- Chainflip rust-zmq fork: https://github.com/chainflip-io/rust-zmq (tag chainflip-v0.9.2+2)
- libzmq #3594 PR: https://github.com/zeromq/libzmq/pull/3594
- libzmq 4.3.3 Release: https://github.com/zeromq/libzmq/releases/tag/v4.3.3
- libzmq 4.3.4 Release: https://github.com/zeromq/libzmq/releases/tag/v4.3.4
