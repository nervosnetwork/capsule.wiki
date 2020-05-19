# SUDT tutorial part 2: SUDT contract

## Simple UDT

We use Simple UDT as an example, to show how to write a contract in Rust.

UDT(user-defined token) can be implemented in several ways in CKB; SUDT is a simple way to implement it.

SUDT stores a 128-bit unsigned integer in a cell to represents the amount of a token.

SUDT perform 2 branches verification:

1. If one of the transaction input has a lock script matching the UDT script argument, the UDT script will be in owner mode. In owner mode no checks are performed, the owner can perform any operations such as issuing more UDTs or burning UDTs. By ensuring at least one transaction input has a matching lock script, the ownership of UDT can be ensured.
2. Otherwise, the UDT script will be in normal mode, where it ensures the sum of all input tokens is not smaller than the sum of all output tokens. Notice one caveat of this UDT script is that only one UDT can be issued for each unique lock script. A more sophisticated UDT script might include other arguments(such as the hash of the first input) as a unique identifier, however for the sake of simplicity, we are happy with this limitation.

## Libraries used in contract

Open `contracts/my-sudt/Cargo.toml`, we have already two dependencies:

``` toml
[dependencies]
ckb-std = "0.2.1"
ckb-types = { package = "ckb-standalone-types", version = "0.0.1-pre.1" }
```

* `ckb-std` is a crate used to handling CKB syscalls.
* `ckb-standalone-types` is a crate that provides the definition of CKB structures.

## Contract code

### Load script

At the beginning of the contract, we need to check the owner mode, if the owner mode is true we simply return `0`, which represents the verification is succeeded.

Notice since we are using no-std Rust, we can't directly use the `std` crate. In the contract, we import the `Vec` struct from the [alloc](https://doc.rust-lang.org/stable/alloc/index.html) crate, which contains heap related structs.

``` rust
use alloc::vec::Vec;
use ckb_std::{
    ckb_constants::{CellField, Source, SysError},
    default_alloc, entry, syscalls,
};
use ckb_types::{packed::Script, prelude::*};

const BUF_LEN: usize = 1024

fn main() -> i8 {
    // load current script
    // check verification branch is owner mode or normal mode
    let script = {
        let mut buf = [0u8; BUF_LEN];
        let len = syscalls::load_script(&mut buf, 0).unwrap();
        Script::new_unchecked(buf[..len].to_vec().into())
    };

    // unpack the Script#args field
    let args: Vec<u8> = script.args().unpack();

    // return success if owner mode is true
    if check_owner_mode(&args).unwrap() {
        return 0;
    }

    // more verifications ...
    return 0;
}
```

### Check inputs

Now we define the `check_owner_mode` function, the function tells us currently is owner mode or normal mode.

We load every input's lock hash to compared with the script's args. If we find an input's lock hash corresponds to the args, we are in owner mode; otherwise, we finally got an `IndexOutOfBound` error which means we are in normal mode.

The `Source::Input` arg and `i` denote we load `input` from index `i`. The `CellField::LockHash` arg denote we 
 only load the field `LockHash` into the `buf`.

We also check the `len` returned by syscall, it's a good practice to always check the loaded length.

``` rust
fn check_owner_mode(args: &[u8]) -> Result<bool, SysError> {
    // With owner lock script extracted, we will look through each input in the
    // current transaction to see if any unlocked cell uses owner lock.
    let mut i = 0;
    let mut buf = [0u8; 32];
    loop {
        // check input's lock_hash with script args
        let len = match syscalls::load_cell_by_field(
            &mut buf,
            0,
            i,
            Source::Input,
            CellField::LockHash,
        ) {
            Ok(len) => len,
            Err(SysError::IndexOutOfBound) => return Ok(false),
            Err(err) => return Err(err)),
        };

        // invalid length of loaded data
        if len != buf.len() {
            return Err(SysError::Unknown(4));
        }

        if args[..] == buf[..] {
            return Ok(true);
        }
        i += 1;
    }
}
```

### Load inputs / outputs UDT amount

### Better error handling


## References

* [C version SUDT](https://github.com/nervosnetwork/ckb-miscellaneous-scripts/blob/master/c/simple_udt.c)
* [Rust libraries](https://github.com/nervosnetwork/capsule/wiki/Rust-libraries)