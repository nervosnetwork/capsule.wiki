With the same rust version and docker image, capsule build is mostly reproducible, with the following caveats:

* The absolute path of host `$CARGO_HOME` may end up in the binary in e.g. panic messages. Use `strings` to check for file paths in the binary. Use `--remap-path-prefix` to replace these paths, e.g.:

```command
$ RUSTFLAGS="--remap-path-prefix=/home/your_user_name/.cargo/registry/src/github.com-1ecc6299db9ec823=/crates.io" capsule build --release
```