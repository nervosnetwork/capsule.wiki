In this tutorial, we use the `ckb-testtool` crate to build transactions and context for our testing.

## Run default tests

`capsule` will automatically generate some testing code; let's try to build and run the tests.

Run `capsule build` to build the contract, then run `capsule test` to run tests.

We'll see the following errors.

``` bash
failures:

---- tests::test_basic stdout ----
thread 'tests::test_basic' panicked at 'pass verification: Error { kind: ValidationFailure(4)

Script }', tests/src/tests.rs:52:5
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace


failures:
    tests::test_basic
```

Check the contract code; the error number `4` is `Error::Encoding`, our contract raises this error when cell data is not a `u128`.

Open the generated test file `tests/src/tests.rs`, let's find out why the generated test failed.

Firstly, the code initializes a `Context`, `Context` is a structure to simulate the chain environment. We use `Context` to deploy exists cells and mock block headers.

`deploy_contract` will return a `out_point` of the contract.

``` rust
// deploy contract
    let mut context = Context::default();
    let contract_bin: Bytes = Loader::default().load_binary("my-sudt");
    let contract_out_point = context.deploy_contract(contract_bin);
```

Then the test calls `build_script` with the contract's `out_point`, this function will return a `Script` which use our contract as it's code.

Notice, the default generated test assumes the contract is a lock_script, but in our case, `my-sudt` is a type_script. We'll fix it later.

Then, the `create_cell` function creates a exists cell in the context, which uses our contract as the `lock` field.

``` rust
 // prepare scripts
    let lock_script = context.build_script(&contract_out_point, Default::default()).expect("script");
    let lock_script_dep = CellDep::new_builder().out_point(contract_out_point).build();

    // prepare cells
    let input_out_point = context.create_cell(
        CellOutput::new_builder()
            .capacity(1000u64.pack())
            .lock(lock_script.clone())
            .build(),
        Bytes::new(),
    );
    let input = CellInput::new_builder()
        .previous_output(input_out_point)
        .build();
```

The following code builds two outputs. And finally, build a transaction struct.

Note the transaction's `outputs_data` must have the same length with the `outputs`, even the data is empty.

The transaction's `cell_deps` field is necessary, which must contain all the scripts we referenced, in this case, we only reference to `my-sudt`. The `complete_tx` function will try to complete the `cell_deps`, which we missed; we already complete the field manually.

``` rust
let outputs = vec![
        CellOutput::new_builder()
            .capacity(500u64.pack())
            .lock(lock_script.clone())
            .build(),
        CellOutput::new_builder()
            .capacity(500u64.pack())
            .lock(lock_script)
            .build(),
    ];

    let outputs_data = vec![Bytes::new(); 2];

    // build transaction
    let tx = TransactionBuilder::default()
        .input(input)
        .outputs(outputs)
        .outputs_data(outputs_data.pack())
        .cell_dep(lock_script_dep)
        .build();
    let tx = context.complete_tx(tx);
```

The last part is verify the transaction:

``` rust
// run
    context
        .verify_tx(&tx, MAX_CYCLES)
        .expect("pass verification");
```

## Write new tests

The default tests create mocked cells, then unlock it to test the behavior of the script.

In our tests, we create mocked SUDT cells then spend them to check the SUDT verification.

`my-sudt` contract is a `type_script`. So we need a `lock_script` for mocked cells; we use `always success` contract, which just returns `0`.

`always success` is builtin in the `ckb-testtool`.

``` rust
use ckb_testtool::{builtin::ALWAYS_SUCCESS, context::Context};

    // deploy always_success script
    let always_success_out_point = context.deploy_contract(ALWAYS_SUCCESS.clone());
```

Before writing the code, let's consider test cases.

1. verify succeed when inputs token equals to outputs token.
2. verify succeed when inputs token is greater than outputs token.
3. verify failed when inputs token is less than outputs token.
4. verify succeed when inputs token is less than outputs token, and `owner mode` is activated.

Those 4 test cases cover the base usage of SUDT.

We define a function `build_test_context` to help us to build transactions.

`build_test_context` takes three args, the first two `inputs_token` and `outputs_token`, which is vectors of `u128`, this function generates SUDT inputs cells and outputs cells according to the two args. The third arg `is_owner_mode` denotes the current transaction is in SUDT owner mode or normal mode.

In the function, we firstly deploy SUDT and `always-success` contracts.

Notice, if `is_owner_mode` is true, we set `lock_script`'s `lock_hash` as `owner script hash`; otherwise we set `[0u8; 32]` which implies we can't enter owner mode.

``` rust
fn build_test_context(
    inputs_token: Vec<u128>,
    outputs_token: Vec<u128>,
    is_owner_mode: bool,
) -> (Context, TransactionView) {
    // deploy my-sudt script
    let mut context = Context::default();
    let sudt_bin: Bytes = Loader::default().load_binary("my-sudt");
    let sudt_out_point = context.deploy_contract(sudt_bin);
    // deploy always_success script
    let always_success_out_point = context.deploy_contract(ALWAYS_SUCCESS.clone());

    // build lock script
    let lock_script = context
        .build_script(&always_success_out_point, Default::default())
        .expect("script");
    let lock_script_dep = CellDep::new_builder()
        .out_point(always_success_out_point)
        .build();

    // build sudt script
    let sudt_script_args: Bytes = if is_owner_mode {
        // use always_success script hash as owner's lock
        let lock_hash: [u8; 32] = lock_script.calc_script_hash().unpack();
        lock_hash.to_vec().into()
    } else {
        // use zero hash as owner's lock which implies we can never enter owner mode
        [0u8; 32].to_vec().into()
    };

    let sudt_script = context
        .build_script(&sudt_out_point, sudt_script_args)
        .expect("script");
    let sudt_script_dep = CellDep::new_builder().out_point(sudt_out_point).build();

    //... more code below
//}
```

Then we build inputs and outputs according to the `inputs_token` and `outputs_token` args.

``` rust
    // ...
    // prepare inputs
    // assign 1000 Bytes to per input
    let input_ckb = Capacity::bytes(1000).unwrap().as_u64();
    let inputs = inputs_token.iter().map(|token| {
        let input_out_point = context.create_cell(
            CellOutput::new_builder()
                .capacity(input_ckb.pack())
                .lock(lock_script.clone())
                .type_(Some(sudt_script.clone()).pack())
                .build(),
            token.to_le_bytes().to_vec().into(),
        );
        let input = CellInput::new_builder()
            .previous_output(input_out_point)
            .build();
        input
    });

    // prepare outputs
    let output_ckb = input_ckb * inputs_token.len() as u64 / outputs_token.len() as u64;
    let outputs = outputs_token.iter().map(|_token| {
        CellOutput::new_builder()
            .capacity(output_ckb.pack())
            .lock(lock_script.clone())
            .type_(Some(sudt_script.clone()).pack())
            .build()
    });
    let outputs_data: Vec<_> = outputs_token
        .iter()
        .map(|token| Bytes::from(token.to_le_bytes().to_vec()))
        .collect();
    // ...
```

In the end, we build the transaction and return it with context.

```
    // build transaction
    let tx = TransactionBuilder::default()
        .inputs(inputs)
        .outputs(outputs)
        .outputs_data(outputs_data.pack())
        .cell_dep(lock_script_dep)
        .cell_dep(sudt_script_dep)
        .build();
    (context, tx)
```

Now we have the helper function `build_test_context`, we can write our tests:

``` rust
#[test]
fn test_basic() {
    let (mut context, tx) = build_test_context(vec![1000], vec![400, 600], false);
    let tx = context.complete_tx(tx);

    // run
    context
        .verify_tx(&tx, MAX_CYCLES)
        .expect("pass verification");
}

#[test]
fn test_destroy_udt() {
    let (mut context, tx) = build_test_context(vec![1000], vec![800, 100, 50], false);
    let tx = context.complete_tx(tx);

    // run
    context
        .verify_tx(&tx, MAX_CYCLES)
        .expect("pass verification");
}

#[test]
fn test_create_sudt_without_owner_mode() {
    let (mut context, tx) = build_test_context(vec![1000], vec![1200], false);
    let tx = context.complete_tx(tx);

    // run
    let err = context.verify_tx(&tx, MAX_CYCLES).unwrap_err();
    assert_error_eq!(err, ScriptError::ValidationFailure(ERROR_AMOUNT));
}

#[test]
fn test_create_sudt_with_owner_mode() {
    let (mut context, tx) = build_test_context(vec![1000], vec![1200], true);
    let tx = context.complete_tx(tx);

    // run
    context
        .verify_tx(&tx, MAX_CYCLES)
        .expect("pass verification");
}
```

Full code is at [my-sudt tests](https://github.com/jjyr/my-sudt/blob/master/tests/src/tests.rs)

Save the code, run `capsule test`, we should see all 4 tests passed.

--------

* next [part 4: Deployment
](https://github.com/nervosnetwork/capsule/wiki/SUDT-tutorial-part-4:-Deployment)