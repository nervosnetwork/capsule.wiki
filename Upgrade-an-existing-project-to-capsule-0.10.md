In capsule 0.10, we have changed the rust recipe to build with [cross](https://github.com/cross-rs/cross) ([#84](https://github.com/nervosnetwork/capsule/issues/84)).

Here's how to upgrade an existing project to work with capsule 0.10:

* Add a `rust-toolchain` file, specifying a recent nightly version, e.g. `nightly-2023-04-20` (or a stable version if you are also [upgrading ckb-std](https://github.com/nervosnetwork/capsule/wiki/Upgrade-Existing-Contracts-to-ckb-std-0.13-and-Stable-Rust)).

  (This replaces the `toolchain` option in `capsule.toml`.)
* Add cross config file `Cross.toml`:

```toml
[build]
default-target = "riscv64imac-unknown-none-elf"

[target.riscv64imac-unknown-none-elf]
image = "nervos/ckb-riscv-gnu-toolchain:focal-20230214"
```

  (This replaces the `docker_image` option in `capsule.toml`.)
* Add `strip = true` in the `[profile.release]` section of `Cargo.toml`.

  (Previously this was accomplished by always passing `-C link-arg=-s` in `RUSTFLAGS`, now you are in control whether or how the release binary is stripped.)
* Update `version` to `0.10.0` in `capsule.toml`.