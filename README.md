> [!IMPORTANT]
> **Aster RPC has moved to [GetAster/aster-rpc](https://github.com/GetAster/aster-rpc).**
> Use the [current SDK installation guides](https://sdk.getaster.now/docs/) and [report issues in the new repository](https://github.com/GetAster/aster-rpc/issues).
> This archive preserves the previous source tree and tags for existing references. The instructions below are historical.

# Aster

Aster is a peer-to-peer SDK for typed RPC, streaming, and shared data. It connects
services by peer identity and uses [Iroh](https://iroh.computer/) for QUIC
connections, NAT traversal, and relay fallback. Applications can define who may
connect and which methods a caller may use.

It is useful when services run on devices or networks where maintaining a public
address for every service is impractical. A connection can cross network
boundaries while the application keeps its service contracts and authorization
rules. Direct connections depend on network conditions; relays provide a fallback.

**Aster is in public preview.** APIs may change before general availability. The [known limitations](docs/KNOWN_ISSUES.md) describe this repository’s earlier source snapshot.

- [Documentation](https://sdk.getaster.now/docs/): concepts, tutorials, and API reference.
- [First service](https://sdk.getaster.now/docs/quickstart/python): Python and TypeScript setup.
- [Run your first Rust service](https://sdk.getaster.now/docs/quickstart/rust/).
- [Packages and supported platforms](https://sdk.getaster.now/docs/reference/compatibility/).

## Language support

Rust, Python, TypeScript, Java, .NET, and Go use the shared Rust engine. RPC
payloads use [Apache Fory](https://fory.apache.org/); matching service contracts
allow callers and servers to use different languages.

| Language | Preview distribution |
| --- | --- |
| Rust | [aster-rpc on crates.io](https://crates.io/crates/aster-rpc) |
| Python | [aster-rpc on PyPI](https://pypi.org/project/aster-rpc/) |
| TypeScript | [@aster-rpc/aster on npm](https://www.npmjs.com/package/@aster-rpc/aster) |
| Java and Kotlin | [Aster Maven repository](https://sdk.getaster.now/docs/bindings/java/) |
| .NET | [Aster NuGet feed](https://sdk.getaster.now/docs/bindings/dotnet/) |
| Go | [Build from source](https://sdk.getaster.now/docs/bindings/go/) |

## Install the preview

### Python

In a Python 3.9–3.13 virtual environment, run

```sh
python -m pip install aster-rpc==0.3.2575
```

The wheel includes the engine for Apple Silicon macOS, Windows x64 and Linux (x86-64 or ARM64 with glibc 2.38 or later).

### TypeScript

In your Node.js project, remove any old `@aster-rpc:registry` override from `.npmrc` and run

```sh
npm install @aster-rpc/aster@0.3.2575
npm install --save-dev typescript@^5 @types/node
```

Follow the [TypeScript build setup](https://sdk.getaster.now/docs/guides/typescript-build-setup/) to configure the compiler.

### Rust

Follow [your first Rust service](https://sdk.getaster.now/docs/quickstart/rust/) for a complete application, including the build script that locates the shared library. Cargo resolves the following dependencies from crates.io.

```toml
[dependencies]
aster = { package = "aster-rpc", version = "=0.3.2575" }
aster-sys = "=9.38.2575"
fory-core = "=1.7.8"
fory-derive = "=1.7.8"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

### Java and .NET

Download the [JVM example](https://sdk.getaster.now/docs/quickstart/java/) or the [.NET example](https://sdk.getaster.now/docs/quickstart/dotnet/). Both projects include the package source configuration for `packages.getaster.now`.

## Try a service

Start with the [first-service tutorial](https://sdk.getaster.now/docs/quickstart/python).
For streaming, sessions, authorization, and cross-language clients, continue to
[Mission Control](https://sdk.getaster.now/docs/quickstart/mission-control).

The earlier source snapshot includes examples under `examples/python/`,
`examples/typescript/`, and `examples/rust/`. Use the linked tutorials for current package examples.

## Architecture

Application APIs call the shared Rust engine. Rust applications use the `aster`
crate; foreign-language bindings bridge into Rust through PyO3, NAPI-RS, or the
C ABI. The engine manages transport, RPC dispatch, and shared services.

| Layer | Responsibility |
| --- | --- |
| Language APIs | Typed services, clients, and language-specific async interfaces |
| RPC | Contract identity, payload framing, deadlines, and streaming |
| Authorization | Peer admission and permissions for service calls |
| Iroh transport | Peer connections, NAT traversal, and relay fallback |

The [architecture reference](https://sdk.getaster.now/docs/reference/architecture)
and [trust model](https://sdk.getaster.now/docs/concepts/trust-model) describe the
configuration and boundaries of these layers.

## Working on the SDK

This repository contains an earlier source snapshot. For current applications use the packages above. The current engine is supplied as a compiled library. See [CONTRIBUTING.md](CONTRIBUTING.md) to contribute to this repository.

## License

[Apache License 2.0](LICENSE).
