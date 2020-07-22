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

### prerequisites

The following must be installed and available to use Capsule.

* Docker - Capsule uses docker to build contracts and run tests. https://docs.docker.com/get-docker/
* ckb-cli (optional) - Capsule requires ckb-cli to enable the smart contract deployment feature. https://github.com/nervosnetwork/ckb-cli/releases

Note: Docker and ckb-cli must be accessible in the PATH in order for them to be used by Capsule.

Note: The current user must have permission to manage Docker instances. [How to manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/).

### Setup dev chain

Follow the guide to setup dev chain: https://docs.nervos.org/docs/basics/guides/devchain

You should be able to start a dev chain and send transactions.

### Install capsule

Install the capsule `v0.1.1`

[Download v0.1.1 binary](https://github.com/nervosnetwork/capsule/releases/tag/v0.1.1)

Or install from source:

``` sh
cargo install capsule --git https://github.com/nervosnetwork/capsule.git --tag v0.1.1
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

Our default contract `my-sudt/contracts/my-sudt` is a regular cargo project.

Open `my-sudt/contracts/my-sudt/src/main.rs` to check the generated code.

``` Rust
#![no_std]
#![no_main]
#![feature(lang_items)]
#![feature(alloc_error_handler)]
#![feature(panic_info_message)]

// Import from `core` instead of from `std` since we are in no-std mode
use core::result::Result;

// Import heap related library from `alloc`
// https://doc.rust-lang.org/alloc/index.html
use alloc::{vec, vec::Vec};

// Import CKB syscalls and structures
// https://nervosnetwork.github.io/ckb-std/riscv64imac-unknown-none-elf/doc/ckb_std/index.html
use ckb_std::{
    entry,
    default_alloc,
    debug,
    high_level::{load_script, load_tx_hash},
    error::SysError,
    ckb_types::{bytes::Bytes, prelude::*},
};

entry!(entry);
default_alloc!();

/// Program entry
fn entry() -> i8 {
    // Call main function and return error code
    match main() {
        Ok(_) => 0,
        Err(err) => err as i8,
    }
}

/// Error
#[repr(i8)]
enum Error {
    IndexOutOfBound = 1,
    ItemMissing,
    LengthNotEnough,
    Encoding,
    // Add customized errors here...
}

impl From<SysError> for Error {
    fn from(err: SysError) -> Self {
        use SysError::*;
        match err {
            IndexOutOfBound => Self::IndexOutOfBound,
            ItemMissing => Self::ItemMissing,
            LengthNotEnough(_) => Self::LengthNotEnough,
            Encoding => Self::Encoding,
            Unknown(err_code) => panic!("unexpected sys error {}", err_code),
        }
    }
}

fn main() -> Result<(), Error> {
    // remove below examples and write your code here

    let script = load_script()?;
    let args: Bytes = script.args().unpack();
    debug!("script args is {:?}", args);

    let tx_hash = load_tx_hash()?;
    debug!("tx hash is {:?}", tx_hash);

    let _buf: Vec<_> = vec![0u8; 32];

    Ok(())
}
```

The generated code demonstrates how to use the `ckb-std` crate, which provides syscall interfaces to interact with CKB environments.

Let's build the contract:

``` sh
# cd into the project directory
cd my-sudt
# build contracts
capsule build
# =>
Building contract my-sudt
    Updating crates.io index
   Compiling cc v1.0.56
   Compiling cfg-if v0.1.10
   Compiling buddy-alloc v0.3.0
   Compiling molecule v0.6.0
   Compiling ckb-allocator v0.1.1
   Compiling ckb-standalone-types v0.0.1-pre.1
   Compiling ckb-std v0.4.1
   Compiling my-sudt v0.1.0 (/code/contracts/my-sudt)
    Finished dev [unoptimized + debuginfo] target(s) in 8.73s
Done
```

If no error occurred, we should find contract binary in the `build/debug` directory:

``` sh
ls build/dev
# =>
my-sudt
```

In the next tutorial, we will learn how to write SUDT contract

-----------

> next [part 2: SUDT contract](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-2:-SUDT-contract)