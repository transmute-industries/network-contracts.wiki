# Transmute DPOS Specs:

This page explains the mechanisms associated with Transmute's Delegated Proof of Stake algorithm.

## Roles

In Transmute DPOS, there are two types of actors:
- Providers whose role is to perform compute and storage jobs on the network.
- Delegators whose role is to stake tokens on a Provider that they trust

## Rounds

At each round a new set of `Providers` are chosen to run jobs on the network.

Round steps:

- A new round can be started by anyone by calling the `initializeRound()` function. It will reset the current `providerPool` and invite `Providers` to register or update their parameters.
- Rounds have a fixed length Election Period that lasts for `electionPeriodLength` number of blocks where `Providers` can register to the `providerPool` and change their parameters, and `Delegators` can vote by bonding some `TSTs` to the `Provider` they trust. The `providerPool` maintains a list of `Providers` sorted by their `totalBondedAmount` 
- After the Election Period, the top `numberOfActiveProviders` of the providerPool will take turns running jobs submitted by Users. The remaining providers in the pool will serve as backup in case a `Provider` resigns during an active round.
- A round will last until someone calls `initializeRound()` again.

Rounds have variable length, but the actual election period `electionPeriodLength` is of fixed length
The details and choice for the implementation can be found [here](https://github.com/transmute-industries/network-contracts/wiki/DPOS-Rounds-debate)

## Mechanisms:

### Delegating tokens

Any address `D` that holds `TSTs` can become a `Delegator` by bonding some of their tokens to an address `P` (the `Delegate`, or `Provider`)

#### Requirements:
- the `Delegator` has to be in the `Unbonded` state (default state)
- the `Delegate` has to be either a registered `Provider` or the `Delegator` himself (in which case he would be bonding tokens to himself).

#### Steps
- `D` has to approve the transfer of his tokens to the contract address by calling `approve(contractAddress, amount)`. The `approve()` function comes from the ERC20 specs and is necessary to allow the contract to hold the bonded tokens. `amount` has to be equal or greater to the amount `D` wishes to stake on `P`.
- `D` calls `bond(providerAddress, bondedAmount)`. `providerAddress` has to be either the address of a registered provider, or the address of `D` himself (necessary step before becoming a provider). This will transfer `bondedAmount` from `D`'s balance to the contract address until `D` decides to `Unbond` / `Withdraw` his tokens. Of course, `D` cannot bond more than his balance (can be checked with `balanceOf()`), or more than the amount he approved in the first step.

#### Limitations
Currently a Delegator cannot bond tokens to different Providers from the same address.
Once `bond()` is successfully called, `D` has to `unbond()` first, and wait the duration of the `unbondingPeriod` before he can bond to another provider

### Registering as a provider



### Resigning as a provider


