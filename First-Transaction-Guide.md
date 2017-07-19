### Download

First of all we need the [Geth client](https://geth.ethereum.org/downloads/) and [Mist Browser](https://github.com/ethereum/mist/releases), download and install them.

## First Step

The first thing to do it's the local node(private net), so we need to open the CMD, and move to the folder where we want to create the database and keystore.



The instruction that we need it's ``` $geth --datadir "dataAddress" --init genesis.json```


We see here 2 instructions that are really important for our private network, the first one is ```--datadir```

# datadir
With this instruction we set the data directory for the databases and keystore, this is where all the information from the blockchain will stock 
