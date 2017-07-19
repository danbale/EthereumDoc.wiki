# Download

First of all we need the [Geth client](https://geth.ethereum.org/downloads/) and [Mist Browser](https://github.com/ethereum/mist/releases), download and install them.

## First Step

The first thing to do it's the local node(private net), so we need to open the CMD, and move to the folder where we want to create the database and keystore.



The instruction that we need it's ``` $geth --datadir.="dataAddress" --init "genesis.json"```


Here we can see 2 really important instructions, the first one is ```--datadir``` and the other one is ```--init```

### --datadir
With this instruction we set the data directory for the databases and keystore, this is where all the information from the blockchain will be stored and the keystore is where the accounts of the private net will be stored.
This function also turns on the private net where we are going to connect the Mist browser.

### --init
This function Bootstrap and initialize a new [genesis block](https://github.com/danbale/EthereumDoc/wiki/Genesis-Block).

> Learn more [geth commands](https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options)
##### Genesis block

The genesis block that we are using in this example it looks like this: 
```
{
    "config": {
        "chainId": 20,
        "homesteadBlock": 0,
        "eip155Block": 0,
        "eip158Block": 0
    },
    "difficulty": "0x400",
    "gasLimit": "0x8000000",
    "alloc": {
    }
}
```
For testing purposes we put a very low ```difficulty``` since we want to [mine](https://github.com/ethereum/wiki/wiki/Mining) ether really fast, also a high ```gasLimit```.

>More info about [genesis block](https://github.com/danbale/EthereumDoc/wiki/Genesis-Block).
##

## Second Step

Now that we have created the database and generated our [genesis block](https://github.com/danbale/EthereumDoc/wiki/Genesis-Block), we can start the server(private net) and to that we need the same instruction that we used before ```--datadir```.


After that we need to attach an instance of ```geth```, the command to do that its ```geth attach```, the command will open the JavaScript Console of ```geth```, the function starts an interactive JavaScript environment (connect to node) and it connects to the server running already.

> Learn more [geth commands](https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options)
##


## Third Step

Now that we have our ```geth instance ``` running on our private net we are going to open ```Mist browser``` and this one will automatically connect to our ```geth instance``` also will connect to the local private net running.





##