# Consuming the Aster Rust SDK

Install [aster-rpc](https://crates.io/crates/aster-rpc) from crates.io. The package provides the Rust API. Its `aster-sys` dependency downloads the matching shared library for your platform and checks the SHA-256 digest.

[Run your first Rust service](https://sdk.getaster.now/docs/quickstart/rust/) to see the Cargo dependencies, build script and a client calling a server in the same program. You do not need a custom Cargo registry.

## Deploy your application

Keep the shared library beside the executable. An offline build can use `ASTER_LIBRARY_DIR` to point at a previously downloaded library. See [aster-sys](https://crates.io/crates/aster-sys) for supported platforms.

## Working with the source snapshot

The `aster` directory in this repository is an earlier native implementation. Its direct access to Iroh and its Cargo features differ from the public package. Follow the [Rust guide](https://sdk.getaster.now/docs/bindings/rust/) for application development.
