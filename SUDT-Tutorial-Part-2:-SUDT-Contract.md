## Simple UDT

We use Simple UDT as an example to show how to write a contract in Rust.

UDT(user-defined token) can be implemented in several ways; SUDT is a simple way to implement it.

SUDT stores a 128-bit unsigned integer in a cell to represents the amount of a token.

SUDT perform two branches verification:

1. If one of the transaction input has a lock script matching the UDT script argument, the UDT script will be in **owner mode**. In owner mode, no checks are performed, the owner can perform any operations such as issuing more UDTs or burning UDTs. By ensuring at least one transaction input has a matching lock script, the ownership of UDT can be ensured.
2. Otherwise, the UDT script will be in **normal mode**, where it ensures the sum of all input tokens is not smaller than the sum of all output tokens. Notice one caveat of this UDT script is that only one UDT can be issued for each unique lock script. A more sophisticated UDT script might include other arguments(such as the hash of the first input) as a unique identifier, however for the sake of simplicity, we are happy with this limitation.

## Libraries used in contract

Open `contracts/my-sudt/Cargo.toml`, we already have a dependency:

``` toml
[dependencies]
ckb-std = "0.4.1"
```

* `ckb-std` crate provides a set of fundamental interfaces to interact with CKB.
* `ckb-standalone-types` crate which re-exported as the `ckb_std::ckb_types` provides the definition of CKB structures.

We can only use crates which supports `no-std` in contracts.

## Contract code

### Load script

At the beginning of the contract, we need to check the status of owner mode; if the owner mode is enabled, we simply skip the verification and return `0`, which represents the verification is succeeded.

To achieve this, we need to load args of the current script, which the generated code already did for us. So we just remove the unused lines from the `main` function.

In the code below, we load the current script(SUDT)'s args field, and invoke `check_owner_mode` which we have not defined yet.

Notice since we are using no-std Rust, we can't directly use the `std` in the code. Instead, we need to import the `Vec` struct from the [alloc](https://doc.rust-lang.org/stable/alloc/index.html) crate, which is a rust builtin crate contains heap related structs.

``` rust
fn main() -> Result<(), Error> {
    // load current script
    // check verification branch is owner mode or normal mode
    let script = load_script()?;
    let args: Bytes = script.args().unpack();

    // unpack the Script#args field
    let args: Vec<u8> = script.args().unpack();

    // return success if owner mode is true
    if check_owner_mode(&args)? {
        return Ok(());
    }

    // more verifications ...
    return Ok(());
}
```

### Check inputs

Now let's implement the `check_owner_mode` function; the function checks the owner mode status.

We need to load every input's lock hash and compare it to the script's args. If we find an input's lock hash corresponds to the script's args, we are in owner mode; otherwise, we iterate all the inputs and finally got an `IndexOutOfBound` error, which means we are in normal mode.

We use [load_cell_lock_hash](https://nervosnetwork.github.io/ckb-std/riscv64imac-unknown-none-elf/doc/ckb_std/high_level/fn.load_cell_lock_hash.html) to load cell's lock hash from CKB. The `Source::Input` and `i` args denote we load `input` from `i-th` inputs.

The error `SysError::IndexOutOfBound` represents that we request an index that does not exist, which means we cannot find a matched input cell, so we return `Ok(false)`.

``` rust
 use ckb_std::{
     high_level::{load_cell_lock_hash},
     ckb_constants::Source,
 };

 fn check_owner_mode(args: &Bytes) -> Result<bool, Error> {
     // With owner lock script extracted, we will look through each input in the
     // current transaction to see if any unlocked cell uses owner lock.
     for i in 0.. {
         // check input's lock_hash with script args
         let lock_hash = match load_cell_lock_hash(
             i,
             Source::Input,
         ) {
             Ok(lock_hash) => lock_hash,
             Err(SysError::IndexOutOfBound) => return Ok(false),
             Err(err) => return Err(err.into()),
         };

         // invalid length of loaded data
         if args[..] == lock_hash[..] {
             return Ok(true);
         }
     }
     Ok(false)
 }
```

### Load inputs / outputs UDT amount

Now let's implement the following parts, if the owner mode is `false`, we should continue the verification: check the amount of input UDT is greater than or equals to the amount of output UDT.

We define two methods: `collect_inputs_amount` to collect amount of input UDT cells, and `collect_outputs_amount` to collect amount of output UDT cells.

Since the data of SUDT is a `u128`, which is 16 bytes, we use a 16 bytes buffer.

Notice the `Source::GroupInput` arg in the syscall, the CKB verification engine automatically group the inputs/outputs by the `lock` and `type` script. Since our purpose is to summarize all SUDT inputs, we only care about the inputs which type is the current script(SUDT), so we use `Source::GroupInput` instead of the `Source::Input` arg.

The `Source::GroupInput` and `i` args denote we load the `i-th` input from the "input group". Beware `i-th` input of `Source::Input`(index of all inputs) may not be the same cell of the `i-th` input of `Source::GroupInput` (index of inputs which lock/type is the current script).

``` rust
const UDT_LEN: usize = 16;

fn collect_inputs_amount() -> Result<u128, Error> {
    // let's loop through all input cells containing current UDTs,
    // and gather the sum of all input tokens.
    let mut inputs_amount: u128 = 0;
    let mut buf = [0u8; UDT_LEN];

    // u128 is 16 bytes
    for i in 0.. {
        let data = match load_cell_data(i, Source::GroupInput) {
            Ok(data) => data,
            Err(SysError::IndexOutOfBound) => break,
            Err(err) => return Err(err.into()),
        };

        if data.len() != UDT_LEN {
            return Err(Error::Encoding);
        }
        buf.copy_from_slice(&data);
        inputs_amount += u128::from_le_bytes(buf);
    }
    Ok(inputs_amount)
}
```

The `collect_outputs_amount` function is similar, except we load data from outputs.

``` rust
fn collect_outputs_amount() -> Result<u128, Error> {
    // With the sum of all input UDT tokens gathered, let's now iterate through
    // output cells to grab the sum of all output UDT tokens.
    let mut outputs_amount: u128 = 0;
    let mut i = 0;

    // u128 is 16 bytes
    let mut buf = [0u8; UDT_LEN];
    for i in 0.. {
        let data = match load_cell_data(i, Source::GroupOutput) {
            Ok(data) => data,
            Err(SysError::IndexOutOfBound) => break,
            Err(err) => return Err(err.into()),
        };

        if data.len() != UDT_LEN {
            return Err(Error::Encoding);
        }
        buf.copy_from_slice(&data);
        outputs_amount += u128::from_le_bytes(buf);
    }
    Ok(outputs_amount)
}
```

We update the `main` function to check inputs/outputs UDT amount:

``` rust
/// Error
#[repr(i8)]
enum Error {
    IndexOutOfBound = 1,
    ItemMissing,
    LengthNotEnough,
    Encoding,
    Amount
}

fn main() -> Result<(), Error> {
    let script = load_script()?;
    let args: Bytes = script.args().unpack();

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
```

### Use Iterator to query cells

In the previous code, we use `for` loop to iterate inputs and outputs, since iteration over cells is a common pattern in CKB programming, `ckb-std` provides a high-level interface [QueryIter](https://nervosnetwork.github.io/ckb-std/riscv64imac-unknown-none-elf/doc/ckb_std/high_level/struct.QueryIter.html) to handle it.

QueryIter needs two args, the first is a loading function, the seconds is `Source`. This is an example to load all grouped inputs cells data `QueryIter::new(load_cell_data, Source::GroupInput)`.

Rewrite our functions:

``` rust
fn check_owner_mode(args: &Bytes) -> Result<bool, Error> {
    // With owner lock script extracted, we will look through each input in the
    // current transaction to see if any unlocked cell uses owner lock.
    let is_owner_mode = QueryIter::new(load_cell_lock_hash, Source::Input)
        .find(|lock_hash| args[..] == lock_hash[..]).is_some();
    Ok(is_owner_mode)
}

fn collect_inputs_amount() -> Result<u128, Error> {
    // let's loop through all input cells containing current UDTs,
    // and gather the sum of all input tokens.
    let mut buf = [0u8; UDT_LEN];

    let udt_list = QueryIter::new(load_cell_data, Source::GroupInput)
        .map(|data|{
            if data.len() == UDT_LEN {
                buf.copy_from_slice(&data);
                // u128 is 16 bytes
                Ok(u128::from_le_bytes(buf))
            } else {
                Err(Error::Encoding)
            }
        }).collect::<Result<Vec<_>, Error>>()?;
    Ok(udt_list.into_iter().sum::<u128>())
}

fn collect_outputs_amount() -> Result<u128, Error> {
    // With the sum of all input UDT tokens gathered, let's now iterate through
    // output cells to grab the sum of all output UDT tokens.
    let mut buf = [0u8; UDT_LEN];

    let udt_list = QueryIter::new(load_cell_data, Source::GroupOutput)
        .map(|data|{
            if data.len() == UDT_LEN {
                buf.copy_from_slice(&data);
                // u128 is 16 bytes
                Ok(u128::from_le_bytes(buf))
            } else {
                Err(Error::Encoding)
            }
        }).collect::<Result<Vec<_>, Error>>()?;
    Ok(udt_list.into_iter().sum::<u128>())
}

```

### Build

Run `capsule build` under the project directory to build the contract.

If no error occurred, then we can find the contract binary at `my-usdt/build/debug/my-sudt`.

In the next series, we will learn how to test and deploy our contract.

## References

* [Full code of my-sudt](https://github.com/jjyr/my-sudt)
* [ckb-std documentation](https://nervosnetwork.github.io/ckb-std/riscv64imac-unknown-none-elf/doc/ckb_std/index.html)
* [Rust libraries](https://github.com/nervosnetwork/capsule/wiki/Rust-libraries)
* [C version SUDT](https://github.com/nervosnetwork/ckb-miscellaneous-scripts/blob/master/c/simple_udt.c)

----------

> next [part 3: Testing
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-3:-Testing)