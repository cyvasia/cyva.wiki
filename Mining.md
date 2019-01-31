Having created a wallet with an account that has some CVA it is time to start mining!

Please consider a dedicated machine and stable internet connection, for mining to be helpful for the blockchain network and other accounts with stake will consider voting for your miner. Otherwise, if the miner node becomes non responsive for some reason, other nodes will learn how to find more reliable miners and vote for those instead.

Below we describe how to create a _miner object_ and assign a key pair with it using `cli_wallet`.
The command `suggest_brain_key` will give us the key pair needed for the miner. Note, this is different from the account keys.
Following commands show how we create the `miner` object
`create_miner`_`account_name`_`"" true`
`update_miner`_`account_name`_`""`_`miner_public_key`_`true`
After this `update_miner`_`account_name`_ will show us the following essential information
`miner ID` - something like `1.4.15`
`signing_key` - aka the miner public key. now this will be the same as what we got originally with `suggest_brain_key`.
We also need to use the miner private key - the pair of the `signing_key`.

Finally we modify the file `~/.cyva/data/cyvad/config.ini` and update the section accordingly
```
miner-id = "1.4.15"
private-key = ["_miner_public_key_", "_miner_private_key_"]
```

This is almost done, now we need to restart the `cyvad`, have some stakeholders vote for our miner and wait for our miner to collect CVA-s in it's vesting balance.

Voting is done as the following
```
vote_for_miner voter_account_name miner_account_name true true
```

Vesting balance is checked with
```
get_vesting_balances miner_account_name
```

Check the `withdraw_vesting` command for converting the vesting balance to CVA.