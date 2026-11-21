# Raffle Deployment Guide and Script Explanation

This beginner guide explains:

1. What deployment means.
2. What each Solidity script in this project does.
3. How the intended deployment script is supposed to work.
4. A current limitation in the unchanged script code.
5. How to deploy successfully on local Anvil from a MetaMask testing wallet without changing the contract or scripts.
6. How to verify that deployment succeeded.

## 1. What deployment means

A Solidity source file on your computer is not automatically available on a blockchain. Deployment sends the compiled contract bytecode to a blockchain as a transaction.

After successful deployment:

- The contract receives a blockchain address.
- The deployer's wallet pays gas.
- Constructor values are permanently stored as immutable configuration where applicable.
- Other wallets can interact with the contract address.

For this project, deploying only `Raffle` is not enough. Raffle also needs:

- A VRF coordinator address.
- A VRF subscription ID.
- A funded subscription.
- The Raffle registered as an allowed subscription consumer.

On a real supported network, Chainlink provides the coordinator. On local Anvil, we deploy a mock coordinator.

## 2. Contracts and scripts involved

| File | Purpose |
|---|---|
| `src/Raffle.sol` | The actual lottery contract |
| `script/DeployRaffle.s.sol` | Main deployment orchestration script |
| `script/HelperConfig.s.sol` | Selects network-specific addresses and settings |
| `script/Interactions.s.sol` | Creates/funds subscriptions and registers consumers |
| `test/mocks/LinkToken.sol` | Local mock LINK token used by script configuration |
| `Makefile` | Short aliases for common Forge commands |

The `.s.sol` files are Foundry scripts. They are not deployed application contracts unless the script explicitly deploys something with `new`.

## 3. Raffle constructor inputs

The Raffle constructor needs six values:

| Input | Local value | Meaning |
|---|---:|---|
| `subscriptionId` | Created during setup | Chainlink VRF subscription used to pay for randomness |
| `gasLane` | Local test key hash | Identifies a VRF gas lane/key hash |
| `interval` | `30` | Minimum seconds between rounds |
| `entranceFee` | `10000000000000000` wei | `0.01 ETH` entry fee |
| `callbackGasLimit` | `500000` | Maximum callback gas for VRF fulfillment |
| `vrfCoordinatorV2` | Local mock address | Contract allowed to deliver randomness |

The local gas lane used by `HelperConfig` is:

```text
0x474e34a077df58807dbe9c96d3c009b23b3c6d0cce433e59bbf5b34f823bc56c
```

## 4. What `DeployRaffle.s.sol` does

The main entry point is:

```solidity
function run() external returns (Raffle, HelperConfig)
```

Its intended sequence is:

### Step 1: Create `HelperConfig`

```solidity
HelperConfig helperConfig = new HelperConfig();
```

This prepares configuration for the current `block.chainid`.

### Step 2: Create the `AddConsumer` helper

```solidity
AddConsumer addConsumer = new AddConsumer();
```

This helper will register the deployed Raffle with the VRF subscription.

### Step 3: Load the active network configuration

```solidity
HelperConfig.NetworkConfig memory config = helperConfig.getConfig();
```

The configuration contains:

- Subscription ID.
- Gas lane.
- Automation interval.
- Entry fee.
- Callback gas limit.
- VRF coordinator address.
- LINK address.
- Account address used by script broadcasts.

### Step 4: Create and fund a subscription when its ID is zero

```solidity
if (config.subscriptionId == 0) {
    // create subscription
    // fund subscription
    // save updated configuration
}
```

The script uses `CreateSubscription` and `FundSubscription` from `Interactions.s.sol`.

### Step 5: Deploy Raffle

The script calls:

```solidity
new Raffle(
    config.subscriptionId,
    config.gasLane,
    config.automationUpdateInterval,
    config.raffleEntranceFee,
    config.callbackGasLimit,
    config.vrfCoordinatorV2_5
);
```

### Step 6: Register Raffle as a VRF consumer

```solidity
addConsumer.addConsumer(
    address(raffle),
    config.vrfCoordinatorV2_5,
    config.subscriptionId,
    config.account
);
```

Without this step, the coordinator rejects random-word requests from Raffle.

### Step 7: Return deployed objects

The script returns the Raffle and HelperConfig instances to the script runtime.

## 5. What `HelperConfig.s.sol` does

`HelperConfig` centralizes values that change between networks.

### Supported chain IDs

```text
Ethereum mainnet: 1
Sepolia:          11155111
Local Anvil:      31337
```

### `NetworkConfig`

Each network configuration stores:

```text
subscriptionId
gasLane
automationUpdateInterval
raffleEntranceFee
callbackGasLimit
vrfCoordinatorV2_5
link
account
```

### Constructor

The constructor stores predefined Sepolia and mainnet configurations.

### `getConfig()`

This reads `block.chainid` and returns the matching configuration.

### `getConfigByChainId(chainId)`

It follows this logic:

1. Return a predefined config when a coordinator exists for the chain.
2. For chain ID `31337`, create or reuse the local Anvil config.
3. Revert for an unsupported chain.

### `getOrCreateAnvilEthConfig()`

On the first local call, it:

1. Deploys `VRFCoordinatorV2_5Mock`.
2. Deploys a local `LinkToken`.
3. Creates a VRF subscription.
4. Stores local entry fee, interval, callback gas, coordinator, LINK, and account values.
5. Uses `vm.deal` in the script simulation to give its configured account test ETH.

Later calls reuse `localNetworkConfig` instead of redeploying mocks inside the same HelperConfig instance.

## 6. What `Interactions.s.sol` does

This file contains three separate Foundry script contracts.

### 6.1 `CreateSubscription`

Main job:

```text
VRF coordinator → createSubscription() → subscription ID
```

It starts a broadcast from the configured account, calls the coordinator, prints the subscription ID, and returns the ID plus coordinator address.

### 6.2 `FundSubscription`

It funds the subscription differently depending on the network.

Local Anvil:

```text
VRF mock → fundSubscription(...)
```

Non-local network:

```text
LINK token → transferAndCall(coordinator, amount, encoded subscription ID)
```

The script's configured funding amount is `3 ether` in LINK-style units.

### 6.3 `AddConsumer`

It calls:

```text
VRF coordinator → addConsumer(subscription ID, Raffle address)
```

Its standalone `run()` function uses `DevOpsTools.get_most_recent_deployment` to locate the latest Raffle deployment for the current chain ID.

## 7. What the Makefile does

The Makefile provides short commands such as:

```text
make anvil
make deploy
make createSubscription
make fundSubscription
make addConsumer
```

For local deployment it is intended to pass:

```text
RPC:         http://localhost:8545
Private key: default Anvil account 0 key
Broadcast:   enabled
```

For Sepolia it reads:

```text
SEPOLIA_RPC_URL
PRIVATE_KEY
ETHERSCAN_API_KEY
```

`make` normally requires Git Bash, WSL, or a Windows Make installation. CMD can use the underlying `forge`, `cast`, and `anvil` commands directly.

## 8. Intended script deployment command

The main script is normally invoked with:

```cmd
forge script script/DeployRaffle.s.sol:DeployRaffle --rpc-url http://127.0.0.1:8545 --private-key YOUR_TEST_PRIVATE_KEY --broadcast -vvvv
```

The intended output is a sequence of transactions that deploys mocks/configuration, deploys Raffle, and registers Raffle as a consumer.

## 9. Important limitation in the current unchanged scripts

The project code is intentionally being kept unchanged. With the current version:

- Local mock/subscription creation begins with `vm.startBroadcast()` using the signer supplied to Forge.
- The local config later stores `FOUNDRY_DEFAULT_SENDER` as `config.account`.
- Raffle deployment and `addConsumer` use `vm.startBroadcast(config.account)`.
- If the supplied MetaMask signer is different from `config.account`, subscription ownership and later calls can come from different addresses.
- `addConsumer` can then revert with `MustBeSubOwner`.

There is another local-flow detail:

- `getOrCreateAnvilEthConfig()` creates a non-zero subscription ID.
- `DeployRaffle` funds only when `subscriptionId == 0`.
- Therefore the local subscription may skip the funding branch in the main script.

This is why the current successful MetaMask-owned local deployment was performed with explicit Foundry commands instead of changing the Solidity scripts.

## 10. Working local deployment without code changes

The following procedure deploys everything from the MetaMask testing wallet while keeping all Solidity files unchanged.

### Safety rules

- Use a testing wallet only.
- Never use a wallet containing real funds.
- Never commit `.env`.
- The `.env` file is already ignored by this repository.
- Anvil state disappears when Anvil stops.

### Step 1: Prepare `.env`

Project-root `.env`:

```env
PRIVATE_KEY=0xYOUR_TEST_WALLET_PRIVATE_KEY
RPC_URL=http://127.0.0.1:8545
```

Do not paste the private key into a README, commit, screenshot, or public chat.

### Step 2: Start Anvil

Open CMD window 1:

```cmd
cd /d C:\KHALID\code\Sylani\Lottery\foundry-smart-contract-lottery-cu
set "PATH=%USERPROFILE%\.foundry\bin;%PATH%"
anvil --disable-code-size-limit
```

`--disable-code-size-limit` is required because the local Chainlink VRF mock is larger than the normal EVM contract-size limit.

Keep this CMD window running.

### Step 3: Prepare deployment CMD

Open CMD window 2:

```cmd
cd /d C:\KHALID\code\Sylani\Lottery\foundry-smart-contract-lottery-cu
set "PATH=%USERPROFILE%\.foundry\bin;%PATH%"
set "RPC=http://127.0.0.1:8545"
```

Load `PRIVATE_KEY` from `.env` into the current CMD session:

```cmd
for /f "tokens=1,* delims==" %A in (.env) do @if /I "%A"=="PRIVATE_KEY" set "ADMIN_KEY=%B"
```

Derive the wallet address:

```cmd
cast wallet address --private-key %ADMIN_KEY%
```

Copy the returned address and set it:

```cmd
set "ADMIN=PASTE_RETURNED_ADDRESS_HERE"
```

### Step 4: Give the MetaMask wallet local test ETH

```cmd
cast rpc anvil_setBalance %ADMIN% 0x56BC75E2D63100000 --rpc-url %RPC%
cast balance %ADMIN% --ether --rpc-url %RPC%
```

Expected balance:

```text
100.000000000000000000
```

This is local test ETH only. It does not affect the wallet on Sepolia or mainnet.

### Step 5: Deploy the VRF mock

```cmd
forge create lib/chainlink-brownie-contracts/contracts/src/v0.8/vrf/mocks/VRFCoordinatorV2_5Mock.sol:VRFCoordinatorV2_5Mock --rpc-url %RPC% --private-key %ADMIN_KEY% --broadcast --constructor-args 250000000000000000 1000000000 4000000000000000
```

Expected output contains:

```text
Deployer:    0x...
Deployed to: 0x...
Transaction hash: 0x...
```

Copy `Deployed to`:

```cmd
set "VRF=PASTE_VRF_ADDRESS_HERE"
```

### Step 6: Create a VRF subscription

```cmd
cast send %VRF% "createSubscription()" --private-key %ADMIN_KEY% --rpc-url %RPC%
```

Copy the transaction hash and inspect its receipt:

```cmd
cast receipt PASTE_TRANSACTION_HASH_HERE --rpc-url %RPC%
```

Find the `SubscriptionCreated` event. Its `topics[1]` value is the subscription ID in hexadecimal form.

Set it:

```cmd
set "SUB_ID=PASTE_TOPICS_1_VALUE_HERE"
```

Keep the `0x` prefix.

### Step 7: Fund the subscription

The installed mock uses `fundSubscription(uint256,uint256)`. Fund it with `100` mock LINK units because this mock's configured base fee and LINK/ETH conversion can charge more than the script's `3`-unit example during fulfillment:

```cmd
cast send %VRF% "fundSubscription(uint256,uint256)" %SUB_ID% 100000000000000000000 --private-key %ADMIN_KEY% --rpc-url %RPC%
```

Expected status:

```text
1 (success)
```

### Step 8: Deploy Raffle from the MetaMask wallet

```cmd
forge create src/Raffle.sol:Raffle --rpc-url %RPC% --private-key %ADMIN_KEY% --broadcast --constructor-args %SUB_ID% 0x474e34a077df58807dbe9c96d3c009b23b3c6d0cce433e59bbf5b34f823bc56c 30 10000000000000000 500000 %VRF%
```

Copy `Deployed to`:

```cmd
set "RAFFLE=PASTE_RAFFLE_ADDRESS_HERE"
```

### Step 9: Register Raffle as a consumer

```cmd
cast send %VRF% "addConsumer(uint256,address)" %SUB_ID% %RAFFLE% --private-key %ADMIN_KEY% --rpc-url %RPC%
```

Expected status:

```text
1 (success)
```

### Step 10: Verify deployment

Check that bytecode exists:

```cmd
cast code %RAFFLE% --rpc-url %RPC%
```

Pass condition: output is longer than only `0x`.

Check the admin/owner:

```cmd
cast call %RAFFLE% "owner()(address)" --rpc-url %RPC%
```

Pass condition: output matches `%ADMIN%`.

Check the entry fee:

```cmd
cast call %RAFFLE% "getEntranceFee()(uint256)" --rpc-url %RPC%
```

Expected:

```text
10000000000000000
```

Check the interval:

```cmd
cast call %RAFFLE% "getInterval()(uint256)" --rpc-url %RPC%
```

Expected:

```text
30
```

Check the initial state:

```cmd
cast call %RAFFLE% "getRaffleState()(uint8)" --rpc-url %RPC%
```

Expected:

```text
0
```

`0` means `OPEN`.

## 11. Current successful deployment example

The deployment performed during this session produced:

```text
MetaMask admin: 0x89516a81daF03bab6Ab8B770161729CC854267b0
VRF mock:       0x2EB02906AF09dFfa697fbb9553d6CB4Fa50c484f
Raffle:         0x4AAab32A4A4cFA7ec38757e92cd0A867AB28A307
Entry fee:      0.01 ETH
Interval:       30 seconds
Initial state:  OPEN
```

The verified Raffle owner matched the MetaMask admin address.

These addresses are valid only while that Anvil session remains active.

## 12. Deployment success checklist

```text
[ ] Anvil is running on chain ID 31337
[ ] MetaMask testing wallet has local test ETH
[ ] VRF mock is deployed from the MetaMask wallet
[ ] VRF subscription is created by the MetaMask wallet
[ ] Subscription is funded
[ ] Raffle is deployed from the MetaMask wallet
[ ] Raffle is registered as a subscription consumer
[ ] Raffle bytecode exists at the deployed address
[ ] owner() equals the MetaMask wallet
[ ] Entry fee equals 0.01 ETH
[ ] Interval equals 30 seconds
[ ] Initial state equals OPEN
```

## 13. Common deployment errors

### `CreateContractSizeLimit`

Restart Anvil with:

```cmd
anvil --disable-code-size-limit
```

Restarting Anvil deletes the previous local state, so begin deployment again from the VRF mock.

### `MustBeSubOwner`

The account calling `addConsumer` is not the subscription owner. Use the same MetaMask testing key for:

- VRF mock deployment.
- Subscription creation.
- Subscription funding.
- Raffle deployment.
- Consumer registration.

### `forge` or `cast` is not recognized

```cmd
set "PATH=%USERPROFILE%\.foundry\bin;%PATH%"
```

### `Connection refused`

Anvil is not running, or the RPC URL/port is incorrect.

### `0x` returned by `cast code`

No contract exists at that address on the currently running Anvil chain. Redeploy and update `%RAFFLE%`.

### Subscription funding function does not exist

Different Chainlink mock versions may use different integer types. This repository's installed mock exposes:

```text
fundSubscription(uint256,uint256)
```

Confirm available methods with:

```cmd
forge inspect lib/chainlink-brownie-contracts/contracts/src/v0.8/vrf/mocks/VRFCoordinatorV2_5Mock.sol:VRFCoordinatorV2_5Mock methods
```

### `InsufficientBalance` during `fulfillRandomWords`

The Raffle pot and VRF subscription are separate balances. This error means the prepaid mock VRF subscription needs more funding; it does not mean the users' ETH pot is missing.

```cmd
cast send %VRF% "fundSubscription(uint256,uint256)" %SUB_ID% 100000000000000000000 --private-key %AUTOMATION_KEY% --rpc-url %RPC%
```

After the funding transaction succeeds, retry the same pending request ID. A failed fulfillment reverts atomically, so the request, player list, and Raffle pot remain pending and safe.

## 14. What to read next

- `ROLES_AND_FUNCTIONS.md` explains admin, user, Automation, and VRF permissions.
- `TESTING_GUIDE.md` provides the complete three-user lottery test scenario.
