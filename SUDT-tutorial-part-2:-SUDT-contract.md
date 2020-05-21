1. [part 1: Setup
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-1:-Setup)
2. [part 2: SUDT contract](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-2:-SUDT-contract)
3. [part 3: Testing
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-3:-Testing)
4. [part 4: Deployment
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-4:-Deployment)

## Simple UDT

We use Simple UDT as an example to show how to write a contract in Rust.

UDT(user-defined token) can be implemented in several ways; SUDT is a simple way to implement it.

SUDT stores a 128-bit unsigned integer in a cell to represents the amount of a token.

SUDT perform two branches verification:

1. If one of the transaction input has a lock script matching the UDT script argument, the UDT script will be in **owner mode**. In owner mode no checks are performed, the owner can perform any operations such as issuing more UDTs or burning UDTs. By ensuring at least one transaction input has a matching lock script, the ownership of UDT can be ensured.
2. Otherwise, the UDT script will be in **normal mode**, where it ensures the sum of all input tokens is not smaller than the sum of all output tokens. Notice one caveat of this UDT script is that only one UDT can be issued for each unique lock script. A more sophisticated UDT script might include other arguments(such as the hash of the first input) as a unique identifier, however for the sake of simplicity, we are happy with this limitation.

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

At the beginning of the contract, we need to check the owner mode; if the owner mode is enabled, we simply return `0`, which represents the verification is succeeded.

In the code below, we load the current script(SUDT) and unpack the args field.

Notice since we are using no-std Rust, we can't directly use the `std` crate in the code. Instead, we import the `Vec` struct from the [alloc](https://doc.rust-lang.org/stable/alloc/index.html) crate, which contains heap related structs.

The `buf` should be large enough to cover the `Script` data, we use `1024` bytes buffer.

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

We load every input's lock hash and compare to the script's args. If we find an input's lock hash corresponds to the script's args, we are in owner mode; otherwise, we finally got an `IndexOutOfBound` error(means we iterated all the inputs) which means we are in normal mode.

The `Source::Input` arg and `i` denote we load `input` from `i-th` inputs. The `CellField::LockHash` arg denotes we only load the `LockHash` field to the `buf`.

We also check the `len` returned by syscall, it's a good practice always to check the loaded length.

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

If the owner mode is `false`, we should continue the verification: check the total input UDT amount is greater than or equals to the total output UDT amount.

We define two methods: `collect_inputs_amount` to collect total input UDT amount, and `collect_outputs_amount` to collect total output UDT amount.

Since the data of SUDT is a `u128`, which is 16 bytes, we use a 16 bytes buffer.

Notice the `Source::GroupInput` arg in the syscall, the CKB verification engine automatically group the inputs/outputs by the `lock` and `type` script. Since our purpose is to summarize all SUDT inputs, we only care about the inputs which type is the current script(SUDT), so we use `Source::GroupInput` instead of the `Source::Input` arg.

The `Source::GroupInput` and `i` denote we load the `i-th` input from the "input group". Beware `i-th` input of `Source::Input`(all inputs) may be or may not be the same cell of the `i-th` input of `Source::GroupInput` (inputs which lock/type is the current script).

``` rust
const UDT_LEN: usize = 16;

fn collect_inputs_amount() -> Result<u128, SysError> {
    // let's loop through all input cells containing current UDTs,
    // and gather the sum of all input tokens.
    let mut inputs_amount: u128 = 0;
    let mut i = 0;

    // u128 is 16 bytes
    let mut buf = [0u8; UDT_LEN];
    loop {
        // check input's lock_hash with script args
        let len = match syscalls::load_cell_data(&mut buf, 0, i, Source::GroupInput) {
            Ok(len) => len,
            Err(SysError::IndexOutOfBound) => break,
            Err(err) => return Err(err.into()),
        };

        if len != UDT_LEN {
            return Err(SysError::Unknown(4));
        }
        inputs_amount += u128::from_le_bytes(buf);
        i += 1;
    }
    Ok(inputs_amount)
}
```

The `collect_outputs_amount` function is similar, except we load data from outputs.

``` rust
fn collect_outputs_amount() -> Result<u128, SysError> {
    // With the sum of all input UDT tokens gathered, let's now iterate through
    // output cells to grab the sum of all output UDT tokens.
    let mut outputs_amount: u128 = 0;
    let mut i = 0;

    // u128 is 16 bytes
    let mut buf = [0u8; UDT_LEN];
    loop {
        // check input's lock_hash with script args
        let len = match syscalls::load_cell_data(&mut buf, 0, i, Source::GroupOutput) {
            Ok(len) => len,
            Err(SysError::IndexOutOfBound) => break,
            Err(err) => return Err(err),
        };

        if len != UDT_LEN {
            return Err(SysError::Unknown(4));
        }
        outputs_amount += u128::from_le_bytes(buf);
        i += 1;
    }
    Ok(outputs_amount)
}
```

We update the `main` function to compare inputs / outputs token amount:

``` rust
    let inputs_amount = collect_inputs_amount()?;
    let outputs_amount = collect_outputs_amount()?;

    // return error if inputs amount < outputs amount
    if inputs_amount < outputs_amount {
        // return error code
        return 5;
    }

    return 0;
```

### Better error handling

In the previous code, we reuse the `SysError` to represent errors for convenience. Now we define our own errors and return reasonable error code for each error branch.

CKB verification allows an `i8` error code, `0` represents success verification, non-zero represents failure. We add `#[repr(i8)]` on our error, and start error code from `1`.

For convenience, we define `From` trait on SysError.

``` rust
// Error codes
#[repr(i8)]
enum Error {
    IndexOutOfBound = 1,
    ItemMissing,
    LengthNotEnough,
    Encoding, // data encoding error
    Amount,   // amount error
}

impl From<SysError> for Error {
    fn from(err: SysError) -> Self {
        use SysError::*;
        match err {
            IndexOutOfBound => Self::IndexOutOfBound,
            ItemMissing => Self::ItemMissing,
            LengthNotEnough(_) => Self::LengthNotEnough,
            Unknown(err_code) => panic!("unexpected sys error {}", err_code),
        }
    }
}
```

Now we replace all `SysError` with `Error`.

For convenience, we define `check` function to return a result, and return error code in the `main` function, the new `check` function and `main` function as below:

``` rust
fn check() -> Result<(), Error> {
    // load current script
    // check verification branch is owner mode or normal mode
    let script = {
        let mut buf = [0u8; BUF_LEN];
        let len = syscalls::load_script(&mut buf, 0)?;
        Script::new_unchecked(buf[..len].to_vec().into())
    };

    // unpack the Script#args field
    let args: Vec<u8> = script.args().unpack();

    // return success if owner mode is true
    if check_owner_mode(&args)? {
        return Ok(());
    }

    let inputs_amount = collect_inputs_amount()?;
    let outputs_amount = collect_outputs_amount()?;

    if inputs_amount < outputs_amount {
        return Err(Error::Amount);
    }

    Ok(())
}

#[no_mangle]
fn main() -> i8 {
    match check() {
        Ok(_) => 0,
        Err(err) => err as i8,
    }
}
```

### Build

Run `capsule build` under the project directory to build the contract.

If no error occurred, then we can find the contract binary at `my-usdt/build/debug/my-sudt`.

In the next series, we will learn how to test and deploy our contract.

## References

* [Full code of my-sudt](https://github.com/jjyr/my-sudt)
* [Rust libraries](https://github.com/nervosnetwork/capsule/wiki/Rust-libraries)
* [C version SUDT](https://github.com/nervosnetwork/ckb-miscellaneous-scripts/blob/master/c/simple_udt.c)