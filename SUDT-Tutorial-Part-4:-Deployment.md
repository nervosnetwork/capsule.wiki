## Setup dev chain and ckb-cli

Follow the guide to setup dev chain: https://docs.nervos.org/dev-guide/devchain.html

Before start, you should make sure:

* you have a local dev chain.
* you can send transactions with ckb-cli to the local dev chain.

## Deployment configuration

Open the `deployment.toml` file:

The `cells` section describes which cells to be deployed.

* `name` field - reference name used in the deployment configuration.
* `enable_type_id` - set to `true` to create a `type_id` for cell.
* `location` - contract binary path.

The `dep_groups` section describes which dep_groups to be created. Dep groups are composited by cells; Dep group is used to simplify `cell_dep` references, refer to a dep group equals to refer to all cells in the dep group. 

In this tutorial, we do not need `dep_groups`.

`lock` section describes the `lock` field of the new deployed cells.

We recommend you set `lock` to the deployer's address(an address that you can unlock) in the dev chain and in the testnet, it easy the updating of the contract.

We uncomment the configuration file and replace the cell name and location with `my-usdt`.

``` toml
[[cells]]
name = "my-usdt"
enable_type_id = false
location = { file = "build/release/my-usdt" }

# # Dep group cells
# [[dep_groups]]
# name = "my_dep_group"
# cells = [
#   "my_cell",
#   "secp256k1_data"
# ]

# Replace with your own lock if you want to unlock deployed cells.
# The deployment code_hash is secp256k1 lock
[lock]
code_hash = "0x9bd7e06f3ecf4be0f2fcd2188b23f1b9fcc88e5d4b65a8637b17723bbda3cce8"
args = "0x0000000000000000000000000000000000000000"
hash_type = "type"
```

Build the release version contract, release version contract contains no debug symbols, which makes the binary smaller.

`capsule build --release`

Deploy the contract, the `--address` option denotes the account that used to collect inputs cells.

`capsule deploy --address <ckt1....>`

If the `ckb-cli` is installed and dev-chain RPC is connectable, we can see the deployment plan:

* `new_occupied_capacity` and `total_occupied_capacity` denotes how many CKB we spend to store cells and data
* `txs_fee_capacity` denotes how many CKB we spend to pay the transaction fee

``` yaml
Deployment plan:
---
migrated_capacity: 0.0 (CKB)
new_occupied_capacity: 33629.0 (CKB)
txs_fee_capacity: 0.0001 (CKB)
total_occupied_capacity: 33629.0 (CKB)
recipe:
  cells:
    - name: my-sudt
      index: 0
      tx_hash: 0x8b496cb19018c475cdc4605ee9cef83cbfe578dce4f81f3367395906eba52c29
      occupied_capacity: 33629.0 (CKB)
      data_hash: 0xaa3d472025e6afefdf3f65c5f9beefd206b4283b30551baef83cbb4762e6d397
      type_id: ~
  dep_groups: []
Confirm deployment? (Yes/No)
```

Type `yes` or `y` to continue. Then input the password to unlock the account.

``` bash
send cell_tx 8b496cb19018c475cdc4605ee9cef83cbfe578dce4f81f3367395906eba52c29
Deployment complete
```

Now the contract is deployed on-chain, you can refer to this contract by using `tx_hash: 0xaa3d472025e6afefdf3f65c5f9beefd206b4283b30551baef83cbb4762e6d397 index: 0` as `out_point`(your `tx_hash` should be another value).

## Migration

If we change the code of the contract and want to deploy again, we can simply run the command again:

`capsule deploy --address ckt1qyq075y5ctzlgahu8pgsqxrqnglajgwa9zksmqdupd`

The default option will automatically migrate our contract: which means destroy the old contract cells and create new cells.

We can see the `new_occupied_capacity` is `0` because of the `capacity` is already covered by the old contract cells. We still need to pay the transaction fee to perform the deployment.

```
Deployment plan:
---
migrated_capacity: 33629.0 (CKB)
new_occupied_capacity: 0.0 (CKB)
txs_fee_capacity: 0.0001 (CKB)
total_occupied_capacity: 33629.0 (CKB)
recipe:
  cells:
    - name: my-sudt
      index: 0
      tx_hash: 0x10d508a0b44d3c1e02982f85a3e9b5d23d3961fddbf554d20abb4bf54f61950a
      occupied_capacity: 33629.0 (CKB)
      data_hash: 0xaa3d472025e6afefdf3f65c5f9beefd206b4283b30551baef83cbb4762e6d397
      type_id: ~
  dep_groups: []
Confirm deployment? (Yes/No)
```

Now, you have learned how to write, test, and deploy contracts, good luck on your journey.