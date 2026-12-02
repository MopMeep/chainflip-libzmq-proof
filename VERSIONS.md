# Chainflip libzmq Exploit — Version Comparison Matrix

## libzmq Releases Relevant to This Incident

| Version | Release Date | stream_engine UAF (#3594) | CVEs / GHSA Advisories |
|---------|-------------|--------------------------|------------------------|
| 4.3.2 | 2019-07-08 | ❌ VULNERABLE | CVE-2019-13132 (CURVE buffer overflow) |
| 4.3.3 | 2020-09-07 | ✅ FIXED | CVE-2020-15166 (CURVE/ZAP DoS), GHSA-qq65-x72m-9wr8 (stack overflow), GHSA-4p5v-h92w-6wxw (memory leak), GHSA-wfr2-29gj-5w87 (memory leak), GHSA-fc3w-qxf5-7hp6 (heap overflow) |
| 4.3.4 | 2021-01-17 | ✅ FIXED | Additional WS use-after-free fix |

## Chainflip's Position

- **Pre-attack**: Running **libzmq 4.3.2** (vulnerable to #3594 use-after-free)
- **Post-patch**: Running libzmq 4.3.4
- **Claim**: "The flaw is corrected in libzmq 4.3.3 and later"

### Exact version confirmed: **libzmq 4.3.2**

Chainflip's `zeromq-src` crate version string is `0.1.10+4.3.2`, where `4.3.2` is the bundled libzmq version. This is confirmed in `zeromq-src/Cargo.toml` at tag `chainflip-v0.9.2+2` of their rust-zmq fork:
```
[package]
name = "zeromq-src"
version = "0.1.10+4.3.2"
```

The `zmq-sys` crate compiles libzmq from source via:
```toml
zeromq-src = { version = "0.1.10", path = "../zeromq-src", optional = true }
```

Source: https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/zeromq-src/Cargo.toml
Source: https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/zmq-sys/Cargo.toml

## Verification

✅ libzmq 4.3.3 release notes confirm: "Fixed #3594 - fixed stream_engine use after free due to concurrent heartbeats" (referencing PR #3594, not a separate issue)
✅ Chainflip's Cargo.toml shows they use libzmq via rust-zmq fork
✅ Chainflip's zeromq-src crate version `0.1.10+4.3.2` confirms they bundled libzmq 4.3.2
✅ Chainflip patched to 4.3.4 after the attack
❌ PR #3594 has NO CVE identifier — no separate GitHub issue exists either
❌ Chainflip did not disclose which libzmq version was running pre-attack (until now)

## Sources

- libzmq 4.3.3 release: https://github.com/zeromq/libzmq/releases/tag/v4.3.3
- libzmq 4.3.4 release: https://github.com/zeromq/libzmq/releases/tag/v4.3.4
- libzmq PR #3594: https://github.com/zeromq/libzmq/pull/3594
- Chainflip Cargo.toml: https://raw.githubusercontent.com/chainflip-io/chainflip-backend/master/Cargo.toml
- Chainflip rust-zmq fork (zeromq-src): https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/zeromq-src/Cargo.toml
- Chainflip rust-zmq fork (zmq-sys): https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/zmq-sys/Cargo.toml
- Chainflip Incident Report Part 2: https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-2
