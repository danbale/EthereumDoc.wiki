# Download

First of all we need the [Geth client](https://geth.ethereum.org/downloads/) and [Mist Browser](https://github.com/ethereum/mist/releases), download and install them.

## First Step

The first thing to do it's the local node(private net), so we need to open the CMD, and move to the folder where we want to create the database and keystore.



The instruction that we need it's ```geth --datadir.="dataAddress" --init "genesis.json"```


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


Once we have the ```Mist browser``` connected to the private net, we should now create 2 accounts, the main account and one secondary to make the transaction possible between 2 accounts. The ```Mist browser``` has an interface where we can interact easily and create the accounts, we just need the password and it will give us the address of the accounts.

### Account
One really important factor about accounts it's to remember the password because there is no way possible to recover your password, If you lose the password you use to encrypt your account, you will not be able to access that account. Repeat: **It is NOT possible to access your account without a password and there is no forgot my password option here. Do not forget it.**

This is how the account address looks like: ```0xde0B245169a9FD93d5F28D9Ec85E60f4cb697BAu```

> Note: This is not a real address, don't use it. For more information about [accounts.](https://github.com/ethereum/go-ethereum/wiki/Managing-your-accounts)

##

## Fourth Step
Now that we have our accounts, we need to [mine](https://github.com/ethereum/wiki/wiki/Mining) some ether to be able to make the transaction.
While mining A static block reward for the 'winning' block, consisting of exactly 5.0 Ether.

Once the mining it's finished, we can make our transaction in the ```Mist browser```, we just going to need the address from the sender, the address from the receiver and the amount of ethers we want to send, then just type the password of the sender account.

We start the mining with the command ````mine.start(1)```, we have to use it on the instance we started.
I have some trouble with that command because it didn't start the mining, so I just had to indicate with this command ```miner.setEtherbase(eth.accounts[0])``` this chooses the main account to give it the ethers.
> Learn more about [mining](https://github.com/ethereum/wiki/wiki/Mining)

##
## Final Step
At this point we will have our transaction waiting to be confirmed, to complete that we must start mining again to make the confirmations about the transaction to complete it.
With the same command we will be able to mine again ````mine.start(1)```
##
