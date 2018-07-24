The Provider Pool is a structure that stores `Providers`, and keep them sorted by the amount `Delegators` bonded to them (a.k.a `totalBondedAmount`). The sorted aspect is important because at the end of each round, the top `numberOfActiveProviders` Providers are selected from the pool to execute jobs on the network. 

It is implemented using two contracts:
- [SortedDoublyLL.sol](https://github.com/transmute-industries/network-contracts/blob/master/contracts/SortedDoublyLL.sol), a library taken from the [LivePeer project](https://github.com/livepeer/protocol/blob/master/contracts/libraries/SortedDoublyLL.sol) that contains the data structure and sorting mechanisms
- [ProviderPool.sol](https://github.com/transmute-industries/network-contracts/blob/master/contracts/ProviderPool.sol) is an interface between the main contract [TransmuteDPOS.sol](https://github.com/transmute-industries/network-contracts/blob/master/contracts/TransmuteDPOS.sol) and the library and allows for future flexibility in the choice of data structure being used. Indeed all tests are written for that interface, and not the library.

[ProviderPool.sol](https://github.com/transmute-industries/network-contracts/blob/master/contracts/ProviderPool.sol) offers several methods to:
- interact with the pool
```solidity
function addProvider(address _provider, uint _bondedAmount) internal;
function updateProvider(address _provider, uint _newBondedAmount) internal;
function removeProvider(address _provider) internal;
```
- view the current state of the pool 
```solidity
function getProvider(address _provider) external view returns (uint, address, address);
function containsProvider(address _provider) external view returns (bool);
```
- set parameters
```solidity
function setMaxNumberOfProviders(uint _maxNumber) external onlyOwner;
```

To see how we wrote tests for internal methods of [ProviderPool.sol](https://github.com/transmute-industries/network-contracts/blob/master/contracts/ProviderPool.sol), read [Testing internal methods](https://github.com/transmute-industries/network-contracts/wiki/Testing-internal-methods)