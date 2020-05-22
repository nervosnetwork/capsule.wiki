In this series tutorial, we write a simple UDT contract. We will learn how to use **capsule** to generate our project, how to build, test our contracts, and how to deploy our contracts to the CKB.

The tutorial has 4 parts:

1. [part 1: Setup
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-1:-Setup)
2. [part 2: SUDT contract](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-2:-SUDT-contract)
3. [part 3: Testing
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-3:-Testing)
4. [part 4: Deployment
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-4:-Deployment)

## Setup environment

### Setup dev chain and ckb-cli

Follow the guide to setup dev chain: https://docs.nervos.org/dev-guide/devchain.html

You should be able to start a dev chain and send transactions.

### Install capsule

Make sure you have `cargo`, `docker` on your system.

Install capsule `v0.0.1-pre.2`

``` sh
cargo install capsule --git https://github.com/nervosnetwork/capsule.git --tag v0.0.1-pre.2
```

Check environment

``` sh
capsule check
# =>
------------------------------
docker	installed
ckb-cli	installed
------------------------------
```

## Setup project

Create a project:

``` sh
capsule new my-sudt
# =>
New project "my-sudt"
Created file "capsule.toml"
Created file "deployment.toml"
Created file "README.md"
Created file "Cargo.toml"
Created "/home/jjy/workspace/my-sudt"
     Created binary (application) `my-sudt` package
Created contract "my-sudt"
Created tests
     Created binary (application) `tests` package
Done
```

## Project layout

Let's check the file layout of `my-sudt`:

``` sh
ls my-sudt
# =>
build  capsule.toml  Cargo.toml  contracts  deployment.toml  migrations  README.md  tests
```

Let's focus on our contract, the default contract is under `contracts` directory:

``` sh
ls my-sudt/contracts/my-sudt
# =>
Cargo.toml  src
```

Our default contract `my-sudt/contracts/my-sudt` is a normal cargo project.

Open `my-sudt/contracts/my-sudt/src/main.rs` to check the generated code.

``` Rust
#![no_std]
#![no_main]
#![feature(lang_items)]
#![feature(alloc_error_handler)]
#![feature(panic_info_message)]

use ckb_std::{entry, default_alloc};

entry!(main);
default_alloc!();

#[no_mangle]
fn main() -> i8 {
    // this contract always return true
    0
}
```

Let's build the contract:

``` sh
# cd into the project directory
cd my-sudt
# build contracts
capsule build
# =>
Building contract my-sudt
    Updating crates.io index
 Downloading crates ...
  Downloaded buddy-alloc v0.2.0
  Downloaded ckb-std v0.1.6
   Compiling buddy-alloc v0.2.0
   Compiling ckb-std v0.1.6
   Compiling my-sudt v0.1.0 (/code)
    Finished release [optimized] target(s) in 9.86s
Done
```

We can find contract binary in the `build/debug` directory:

``` sh
ls build/dev
# =>
my-sudt
```

In the next tutorial, we will learn how to write SUDT contract

-----------

> next [part 2: SUDT contract](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-2:-SUDT-contract)