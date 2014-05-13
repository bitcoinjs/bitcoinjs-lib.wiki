# What is this?

A list of the objects and functions in bitcoinjs-lib, along with descriptions of what they do.

This documentation assumes you have imported bitcoinjs-lib under the name Bitcoin. For example:

    var Bitcoin = require('bitcoinjs-lib');

## Bitcoin.Wallet([seed, [options]])

A hierarchical-deterministic Bitcoin wallet.

### Parameters

`seed` *(optional)*  
The seed to use for creating the wallet. If omitted, a random one is generated instead.

`options` *(optional)*  
An object representing additional options for instantiating the wallet.

### Functions

*Coming soon*


### Examples

*Coming soon*


## Bitcoin.HDWallet(seed, networkString)

A parent hierarchical-deterministic wallet key capable of generating new child keys, which can then generate addresses.

This piece may be renamed in the near future, so referring to it in your code directly is discouraged.

### Parameters

`seed`  
The seed to use for creating the key.

`networkString`  
The network the key will be generating addresses for. Must be a reference to a key on the `Bitcoin.Networks` object.

### Functions

*Coming soon*


### Examples

*Coming soon*


## Bitcoin.networks

A global object containing all the settings necessary for bitcoinjs-lib to operate on different networks. Currently supported networks and their keys:

- `bitcoin` - The Bitcoin network.
- `testnet` - The Bitcoin test network.
- `litecoin` - The Litecoin network.
- `dogecoin` - The Dogecoin network. (So wow.)

### Functions

None at this time.