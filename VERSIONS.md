# Chainflip libzmq Exploit — Version Comparison Matrix

## libzmq Releases Relevant to This Incident

| Version | Release Date | stream_engine UAF (#3594) | CVEs / GHSA Advisories |
|---------|-------------|--------------------------|------------------------|
| 4.3.2 | 2019-07-08 | ❌ VULNERABLE | CVE-2019-13132 (CURVE buffer overflow) |
| 4.3.3 | 2020-09-07 | ✅ FIXED | CVE-2020-15166 (CURVE/ZAP DoS), GHSA-qq65-x72m-9wr8 (stack overflow), GHSA-4p5v-h92w-6wxw (memory leak), GHSA-wfr2-29gj-5w87 (memory leak), GHSA-fc3w-qxf5-7hp6 (heap overflow) |
| 4.3.4 | 2021-01-17 | ✅ FIXED | Additional WS use-after-free fix |

## Chainflip's Position

- **Pre-attack**: Running libzmq version < 4.3.3 (exact version not disclosed)
- **Post-patch**: Running libzmq 4.3.4
- **Claim**: "The flaw is corrected in libzmq 4.3.3 and later"

## Verification

✅ libzmq 4.3.3 release notes confirm: "Fixed #3594 - fixed stream_engine use after free due to concurrent heartbeats"
✅ Chainflip's Cargo.toml shows they use libzmq via rust-zmq fork
✅ Chainflip patched to 4.3.4 after the attack
❌ Issue #3594 has NO CVE identifier
❌ Chainflip did not disclose which libzmq version was running pre-attack

## Sources

- libzmq 4.3.3 release: https://github.com/zeromq/libzmq/releases/tag/v4.3.3
- libzmq 4.3.4 release: https://github.com/zeromq/libzmq/releases/tag/v4.3.4
- libzmq PR #3594: https://github.com/zeromq/libzmq/pull/3594
- Chainflip Cargo.toml: https://raw.githubusercontent.com/chainflip-io/chainflip-backend/master/Cargo.toml
- Chainflip Incident Report Part 2: https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-2
