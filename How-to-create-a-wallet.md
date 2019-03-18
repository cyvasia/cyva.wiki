_cli_wallet_ will create _~/.cyva/wallet.json_ file the first time it needs to save credentials and keep the private data inside that file.

Before anything important can be done, `set_password`_`password`_ command must be issued with a strong password to encrypt the private credentials. On every startup of cli_wallet, `unlock`_`password`_ is used to unlock the funds of the wallet.

Assuming we have keys of an account that is registered in the blockchain as owner of some CVA, `import_key`_`public_key private_key`_ command makes the wallet able to control the funds.
CVA is not given for free, initially only ITO participants are distributed CVAs and are able to transfer funds to others.

`suggest_brain_key` creates a pair of public and private keys along with the "brain_key", a recovery phrase that can be memorized if trained hard. This does not add any information to the blockchain, but the generated public key can be used by another user to transfer funds with command `transfer`_`owner_public_key receiver_public_key 1 CVA "details" true`_. After funds are received on a newly generated public key it is possible to import the keys in cli_wallet.