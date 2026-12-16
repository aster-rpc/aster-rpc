# aster

Native Rust API for **Aster** — peer-to-peer transport built on
[iroh](https://github.com/n0-computer/iroh): content-addressed blob storage,
CRDT documents, and gossip pub-sub over QUIC.

For current applications, use [aster-rpc on crates.io](https://crates.io/crates/aster-rpc). This earlier source snapshot is a facade
over the internal `aster_transport_core` backend (the Python / TypeScript /
Go / Java / .NET bindings wrap the same core).

## Quick start

This fragment runs inside an async function returning `aster::Result<()>`.
Supply `my_32_byte_seed` from your application's namespace-key storage.

```rust
use aster::{AsterConfig, Node, RelayMode};

let node = Node::start(
    AsterConfig::builder()
        .persistent("/var/lib/my-app")
        .relay(RelayMode::Default)
        .build(),
)
.await?;

// Blobs
let hash = node.blobs().add_bytes(b"hello".to_vec()).await?;
let bytes = node.blobs().read_to_bytes(&hash).await?;

// Docs (deterministic config namespace)
let secret = aster::NamespaceSecret::from_bytes(my_32_byte_seed);
let doc = node.docs().open_or_import_write_namespace(secret).await?;
let author = node.docs().default_author().await?;
doc.set_bytes(&author, b"key".to_vec(), b"val".to_vec()).await?;

node.shutdown().await;
```

See `examples/quickstart.rs` for an end-to-end persistence round-trip.

## Selected Cargo features

| Feature | Default | Gates |
|---------|---------|-------|
| `blobs` | ✅ | `Node::blobs()` |
| `docs` | ✅ | `Node::docs()` |
| `gossip` | ✅ | `Node::gossip()` |
| `rpc` | — | Typed RPC services, clients and streaming |
| `discovery` | — | mDNS local discovery config |
| `hooks` | — | (reserved) |

Admission (`Node::take_admission()`) additionally requires the node to be
started with `AsterConfig::builder().hooks(true)`.

## Depending on this crate

For new applications use [aster-rpc on crates.io](https://crates.io/crates/aster-rpc). Follow [your first Rust service](https://sdk.getaster.now/docs/quickstart/rust/) for the build script and a complete example. The current SDK uses a compiled engine. The crate here describes the older source snapshot in this repository.

## Preview status

Rust RPC services, clients and streaming ship behind the `rpc` feature.
Aster 0.3 is a preview release; see the [Rust getting-started guide](../docs/aster-rust-getstarted.md)
for examples and current limits.
