This page explains the mechanisms associated with Transmute's Delegated Proof of Stake algorithm.

- For `Delegators`:
    - [Delegating/Bonding tokens](#delegatingbonding-tokens)
    - [Unbonding tokens](#unbonding-tokens)
    - [Withdrawing tokens](#withdrawing-tokens)
    - [Rebonding tokens](#rebonding-tokens)
- For `Providers`:
    - [Registering](#registering)
    - [Updating parameters](#updating-parameters)
    - [Resigning](#resigning)

# Roles

## Actors
In Transmute DPOS, there are two types of actors:
- `Providers` whose role is to perform jobs on the network.
- `Delegators` whose role is to select the `Providers` by staking tokens on the one(s) they trust

## Providers states
`Providers` are at any time in one of the following states
- `Unregistered` (default) when they haven't registered their parameters or when they have resigned from their role
- `Registered` when they have registered their parameters

## Delegators states
`Delegators` are at any time in one of the following states
- `Unbonded` (default) when they haven't bonded to any `Provider` or when they have successfully withdrawn their tokens after unbonding
- `UnbondedWithTokensToWithdraw` when they have unbonded but not yet withdrawn their tokens
- `Bonded` when they have bonded their tokens to a `Provider`

# Mechanisms for Delegators

## Delegating/Bonding tokens

An address `D` that holds `TSTs` can become a `Delegator` by bonding their tokens to an address `P` (the Delegate, or `Provider`).
It is done by calling the function 
```solidity
function bond(address _provider, uint _amount)
```
- `_provider` is the address of the provider that `D` wants to delegate to.
- `_amount` is the amount of TSTs that `D` wants to delegate to `_provider`.

### Requirements
- the sender (ie the `Delegator`) has to be in the `Unbonded` state (default state). You may call `delegatorStatus(address _delegator)` to check your state as a `Delegator`.
- `_provider` has to the address of either:
    - a registered `Provider` in which case the `Delegator` is staking on the `Provider` so that he can run jobs on the network
    - the sender (ie the `Delegator`) himself, in which case he would be staking tokens on himself in order to register as a Provider. See [Registering as a Provider section](#registering)
- `_amount` has to be > 0

### Steps
- `D` calls `approve(contractAddress, amount)` in order to approve the transfer of his tokens to the contract address. The `approve()` function comes from the ERC20 specs and is necessary to allow the contract to transfer the tokens from the `Delegator`'s address to the contract's address. `amount` has to be equal or greater to the amount `D` wishes to stake on `P`.
- `D` calls `bond(_provider, _amount)`. This will transfer `_amount` from `D`'s balance to the contract address until `D` decides to [Unbond](#unbonding-tokens) / [Withdraw](#withdrawing-tokens) his tokens. Of course, `D` cannot bond more than his balance (can be checked with `balanceOf(_address)`), or more than the amount he approved in the first step.

### Important
- A `Delegator` cannot bond tokens to different `Providers` from the same address.
Once `bond()` is successfully called, `D` has to `unbond()` first, and wait the duration of the `unbondingPeriod` before he can bond to another provider

## Unbonding tokens

A `Delegator D` that is delegating towards a `Provider P` may unbond his tokens by calling the function
```solidity
function unbond()
```

### Requirements
- `D` must be in the `Bonded` state

### Steps
- `D` calls `unbond()`
- `D` is removed from the `delegators` mapping, and the amount previously bonded is subtracted from the `Provider`'s `totalBondedAmount`.
- `D` enters the `UnbondedWithTokensToWithdraw` state and an entry in the `withdrawInformations` mapping is created, containing the amount that can be withdrawn, and the block from which it can be withdraw. `withdrawBlock = currentBlock + unbondingPeriod` 

### Important
- This process does not give `D` his tokens back, `D` will have to wait out the `unbondingPeriod` and then follow the [Withdrawing tokens](#withdrawing-tokens) procedure.
- If a `Provider` calls this function, it will break the rule that a `Provider` has to be a `Delegator` to himself. Therefore it will delete the `Provider` from the `providers` mapping with the `resignAsProvider()` function

## Withdrawing tokens

A `Delegator` D that has unbonded his tokens may call this function to get his tokens back. 
```solidity
function withdraw()
``` 

### Requirements
- `D` must be in the `UnbondedWithTokensToWithdraw` state
- `D` must have waited the `unbondingPeriod`. The block after which it is ok to withdraw is stored in `withdrawInformation.withdrawBlock`

### Steps
- `D` calls `withdraw()`
- `D` enters the `Unbonded` state
- `D` gets his tokens back. They are transfered from the contract's address back to `D`'s address. 

## Rebonding tokens

A Delegator that has unbonded can rebond his new tokens to a new Provider without having to withdraw them first.
It is done by calling the function 
```solidity
function rebond(address _provider)
```
- `_provider` is the address of the provider that `D` wants to rebond to.

### Requirements
- the sender (ie the `Delegator`) has to be in the `Unbonding` state. You may call `delegatorStatus(address _delegator)` to check your state as a `Delegator`.
- `_provider` has to the address of either:
    - a registered `Provider` in which case the `Delegator` is staking on the `Provider` so that he can run jobs on the network
    - the sender (ie the `Delegator`) himself, in which case he would be staking tokens on himself in order to register as a Provider. See [Registering as a Provider section](#registering)

### Steps
- `D` calls `rebond(_provider)` and enters the `Bonded` state.

### Important
- A Delegator cannot choose the amount to rebond. It will automatically be the amount that was bonded to the previous `Provider`. Here is an example why it does not work to be able to choose a rebonded amount different to the one previously bonded:

    - D bond 10 TST to P
    - D unbonds, so an unbondingInformation object is created containing "withdrawBlock" and "amount" information, that can be used for `withdraw()` or for `rebond()`
    - if D rebonds less than 10 TST, let's say 6 there is a problem. It puts D in an in between state where he is Bonded to a new Provider but he still Unbonding because he has unbondingInformation (the 4 TST left). Moreover this new unbondingInformation object can't be treated like the previous one because it can only be `withdrawn()` not `rebonded()` (or else D would bond to two different providers which is against the rules).
    - else D rebonds exactly 10 TST then D is Bonded to the new Provider and unbondingInformation is deleted


# Mechanisms for Providers

## Registering

An address `P` may register their parameters on the contract by calling the function 
```solidity
function provider(uint _pricePerStorageMineral, uint _pricePerComputeMineral, uint _blockRewardCut, uint _feeShare)
```
- `_pricePerStorageMineral` is the price the `Provider` will charge per `Storage Mineral`
- `_pricePerComputeMineral` is the price the `Provider` will charge per `Compute Mineral`
- `_blockRewardCut` is the percentage of the block reward that bonded nodes will pay this `Provider` for successful role fulfillment
- `_feeShare` is the percentage of the fees from providing mineral work that the `Provider` is willing to share with bonded nodes who delegate towards it.

### Requirements:
- The `P` has to be a `Delegator` to himself (i.e he must have called `bond()` on himself prior to registering).
- Parameters have to be valid:
    - `pricePerStorageMineral` and `pricePerComputeMineral` have to integers
    - `blockRewardCut` and `feeShare` have to be valid percentages
- `P` must call `provider()` before the active round is locked (`rateLockDeadline` parameter). After the lock, `P` must wait for the start of the next round. `P` may start it by calling the `initializeRound()` function.

### Steps
- `P` must delegate to himself. See the [Delegating/Bonding section](#delegatingbonding-tokens)
- `P` calls the `provider()` function with the parameters he wishes to register

## Updating parameters
An existing `Provider` may update their parameters on the contract by calling the function 
```solidity
function provider(uint _pricePerStorageMineral, uint _pricePerComputeMineral, uint _blockRewardCut, uint _feeShare)
```

Same as the [Registering as a provider](#registering)

## Resigning

If a Provider wishes to resign, he may call the function.
```solidity
function unbond()
```

Same as the [Unbonding tokens](#unbonding-tokens) section.

# Rounds

At each round a new set of `Providers` are chosen to run jobs on the network.

Round steps:

- A new round can be started by anyone by calling the `initializeRound()` function. It will reset the current `providerPool` and invite `Providers` to register or update their parameters.
- Rounds have a fixed length Election Period that lasts for `electionPeriodLength` number of blocks where `Providers` can register to the `providerPool` and change their parameters, and `Delegators` can vote by bonding some `TSTs` to the `Provider` they trust. The `providerPool` maintains a list of `Providers` sorted by their `totalBondedAmount` 
- After the Election Period, the top `numberOfActiveProviders` of the providerPool will take turns running jobs submitted by Users. The remaining providers in the pool will serve as backup in case a `Provider` resigns during an active round.
- A round will last until someone calls `initializeRound()` again.

Rounds have variable length, but the actual election period `electionPeriodLength` is of fixed length
The details and choice for the implementation can be found [here](https://github.com/transmute-industries/network-contracts/wiki/DPOS-Rounds-debate)

# Parameters

TODO