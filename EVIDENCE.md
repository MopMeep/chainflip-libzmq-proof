# Chainflip Backend — libzmq Dependency Evidence

## Cargo.toml excerpt (chainflip-io/chainflip-backend master)

```toml
zmq = { git = "https://github.com/chainflip-io/rust-zmq.git", tag = "chainflip-v0.9.2+2" }
```

Source: https://raw.githubusercontent.com/chainflip-io/chainflip-backend/master/Cargo.toml

## rust-zmq fork Cargo.toml (chainflip-v0.9.2+2)

```toml
[package]
name = "zmq"
version = "0.9.2"

[dependencies]
libc = "0.2.15"
log = "0.4.3"
zmq-sys = { version = "0.11.0", path = "zmq-sys" }
bitflags = "1.0"
```

Source: https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/Cargo.toml

The `zmq-sys` crate links against **libzmq** (the C ZeroMQ library). With `vendored` feature, it compiles libzmq from source at build time.

## Engine P2P Source

`engine/p2p/src/lib.rs` in chainflip-backend handles validator peer-to-peer communication — this is where ZeroMQ sockets are used for inter-validator messaging.

Source: https://raw.githubusercontent.com/chainflip-io/chainflip-backend/master/engine/p2p/src/lib.rs

## libzmq Version Timeline

| Version | Date | stream_engine UAF (#3594) | Notes |
|---------|------|--------------------------|-------|
| 4.3.2 | 2019-07-08 | ❌ Vulnerable | CVE-2019-13132 also present | **Chainflip was running this version** |
| 4.3.3 | 2020-09-07 | ✅ Fixed | Multiple security fixes including #3594 |
| 4.3.4 | 2021-01-17 | ✅ Fixed | Additional WS use-after-free fix |

### Exact version Chainflip was running: **libzmq 4.3.2**

Chainflip's `zeromq-src` crate version string is `0.1.10+4.3.2`, where `4.3.2` is the bundled libzmq version. This is confirmed in `zeromq-src/Cargo.toml` at tag `chainflip-v0.9.2+2` of their rust-zmq fork.

Source: https://raw.githubusercontent.com/chainflip-io/rust-zmq/chainflip-v0.9.2+2/zeromq-src/Cargo.toml
