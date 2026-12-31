# Vinu SFC

## Supported operating system

The project is supported on all UNIX (and UNIX-like) OS's and not supported on Windows.

## Dependencies

Make sure you have docker (>= v20) installed.

```bash
docker -v
```

Make sure you have node (>= v16.20.0) and npm (>= v8.18.0) installed.

```bash
node -v
npm -v
```

Make sure you have yarn classic (1.x, >= v1.22.19) installed; `packageManager` pins yarn@1.22.22 for corepack. Yarn 2+ is not supported (the `resolutions` use yarn 1 glob syntax).

```bash
yarn -v
```

## Build

```bash
$ yarn
$ make
```

## Project Structure

This is a truffle javascript project.
Solidity version `0.5.17`. For the contracts to work correctly, the experimental pragma ABIEncoderV2 was used.

### Tests

Tests are found in the `./test/` folder.

To run tests

```bash
$ yarn ganache-cli --gasLimit 50000000 --gasPrice 0 --allowUnlimitedContractSize --defaultBalanceEther 5000000000
$ yarn test
```

It is recommended to close all other applications while running tests, otherwise tests may fail due to time out.

### Contracts

Solidity smart contracts are found in `./contracts/`.
`./contracts/test` folder contains mock contracts that are used for testing purposes.

## Test Coverage

The checked-in `truffle-config.js` sets neither the `solidity-coverage` plugin nor the Solidity `0.5.17` compiler. Before running coverage, copy the `compilers` and `plugins` settings from `truffle-config_back.js` into it. `truffle-config.js` also needs a `.secret` file to load.

```bash
$ yarn truffle run coverage
```

## Technical Requirements

The technical requirement document describes the product's functionality and purpose.
It can be found [here](https://drive.google.com/drive/folders/1s8bOV2v7yDzQoq3FML-vuvvMvAHBWePa).

## Implementation Details

### Audit scope

The following files contain code that will be deployed in genesis block on mainnet and thus require a security audit:

- `SFC.sol`
- `NodeDriver.sol`
- `NetworkInitializer.sol`
- `StakersConstants.sol`
- `Initializable.sol`
- `Ownable.sol`
- `Version.sol`
- `Decimal.sol`

### Architecture

The system consists of several contracts that implement the underlying proof-of-stake blockchain system and system node contracts. 

The core contract is `SFC`. It maintains a group of validators and their delegations. It distributes the rewards, based on internal transaction created by the node.

The `NodeDriver` and `NodeDriverAuth` contracts are designed to manage the entire blockchain system (increase the native balance, nonce, manage contract storage slots etc.).

The `NetworkInitializer` contract is intended for initializing `SFC`, `NodeDriver` and `NodeDriverAuth` contracts in one call to allow fewer genesis transactions.

### Role Model

The `SFC` and `NodeDriverAuth` contracrs has one owner role:

- In `SFC` contract the owner can update such parameters as base validators reward per second, offline penalty threshold blocks and time, slashing refund ratio, native token total supply. Also owner can mint native token and update `StakeTokenizer` contract address.

- In `NodeDriverAuth` contract the owner can migrate `NodeDriverAuth` contract to new address, upgrade the code of some contract, increase the nonce of some address, update the network rules, update the network version and increase the number of epochs in the blockchain.

### Backend

The contracts system is deployed in the genesis block and controlled by the fantom go-opera node with its modifications.

### Notes

The getStakes function does not guarantee that the order of stakes will be maintained over time. External agents
(including other contracts) shouldn't assume the ordering to be consistent.
