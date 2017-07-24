## Gas

Gas is the internal pricing for running a transaction or contract in Ethereum. At the time of writing before the launch of Frontier it is fixed to 10 Szabo, which is about 1/100,000 of an Ether. It's to decouple the unit of Ether (ETH) and its market value from the unit to measure computational use (gas). Thus, a miner can decide to increase or decrease the use of gas according to its needs, while if need be, the price of gas can be increased or decreased accordingly, avoiding a situation in which an increase in the price of ETH would cause the need to change all gas prices. This is also a response to the discussion in bitcoin about fees structure.

## Difference between Gas and Ether

All actions and computations on the Ethereum network has a gas cost (or a gas fee). The gas costs are constant, that is to say that identical transactions/computations/requests should cost the same, and this is the driving principle between why are Ether and Gas are separate entities. If it isn't clear, Gas is an abstract notion of the value of a computation

Ether is the native token of the Ethereum network, and as with any token, Ether is somewhat volatile in terms of its price and value, it won't cost the same over time. So instead of using Ether, we make a conversion ratio between Ether and Gas called the gas price which can change in response to changes to the price of Ether to keep the price of Gas the same. The price volatility is effectively absorbed by Ether.

This is not only good for the users who want price stability, but also network maintainers since they also benefit from the price stability.

The concept of gas and gas prices is actually very useful, because you can have gas prices or conversion ratios in terms of tokens or currencies other than Ether. It may or may not further stabilize the price of gas, but it would certainly decrease the hurdles to using the Ethereum Network. You wouldn't need to buy Ether to use the network, you could use USD.