## Genesis Block
The Genesis block is the start block of the Blockchain - the first block, block 0, and the only block that does not point to a predecessor block. the genesis block is hard coded into clients, but in Ethereum it can be whatever you like. This gives us lots of options to create a customized, private blockchains based on our needs. Ethereum's consensus algorithm ensures that no other node will agree with your version of the blockchain unless they have the same genesis block.

The type of the file should be JSON.

This is an example of how the genesis file looks like.
```
{
    "config": {
        "chainId": 15,
        "homesteadBlock": 0,
        "eip155Block": 0,
        "eip158Block": 0
    },
    "difficulty": "200000000",
    "gasLimit": "2100000",
    "alloc": {
        "7df9a875a174b3bc565e6424a0050ebc1b2d1d82": { "balance": "300000" },
        "f41c74c9ae680c1aa78f42e5647a62f353b7bdde": { "balance": "400000" }
    }
}
```

```chainId``` - identifies the current chain and is used for replay protection. You should set it to a unique value for your private chain.

```homesteadBlock``` - your chain won't be undergoing the switch to Homestead, so leave this as 0. 

```eip155Block ``` - your chain won't be hard-forking for these changes, so leave as 0. 

```eip158Block ``` - your chain won't be hard-forking for these changes, so leave as 0.

```difficulty``` - A scalar value corresponding to the difficulty level applied during the nonce discovering of this block. It defines the mining Target, which can be calculated from the previous block’s difficulty level and the timestamp. The higher the difficulty, the statistically more calculations a Miner must perform to discover a valid block.

```gasLimit``` - A scalar value equal to the current chain-wide limit of Gas expenditure per block. High in our case to avoid being limited by this threshold during tests. Note: this does not indicate that we should not pay attention to the Gas consumption of our Contracts.

```alloc``` - Allows defining a list of pre-filled wallets. That’s an Ethereum specific functionality to handle the “Ether pre-sale” period. Since we can mine local Ether quickly, we don’t use this option.