# xiks-sdk

Ergonomic Rust SDK for building **Xiks** WebAssembly Component Model (`wasm32-wasip2`) userbot plugins.

## Usage

```toml
[package]
name = "my-xiks-plugin"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
xiks-sdk = { git = "https://github.com/xiks-userbot/xiks-sdk" }
xiks-types = { git = "https://github.com/xiks-userbot/xiks-types" }
```

Build as a `wasm32-wasip2` component:

```powershell
rustup target add wasm32-wasip2
cargo build --target wasm32-wasip2 --release
```

## License

Dual-licensed under `MIT OR Apache-2.0`.
