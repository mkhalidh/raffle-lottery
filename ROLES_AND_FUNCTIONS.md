# Raffle Roles and Functions

This beginner guide explains which functions belong to the admin, normal lottery users, Chainlink Automation, and Chainlink VRF.

The contract used in the current Anvil session is:

```text
Raffle: 0x4AAab32A4A4cFA7ec38757e92cd0A867AB28A307
RPC:    http://127.0.0.1:8545
```

Anvil keeps data in memory. If Anvil restarts, the address above may no longer contain the contract. Redeploy and replace the address when necessary.

## 1. Roles in this project

| Role | Current testing account | What it does |
|---|---|---|
| Admin/deployer | MetaMask wallet `0x89516a81daF03bab6Ab8B770161729CC854267b0` | Owns the Raffle and manages ownership/VRF coordinator settings |
| Normal users | Separate Anvil accounts | Enter the Raffle and read public information |
| Automation | Anvil account 0 during local testing | Calls `performUpkeep` when the Raffle is ready |
| VRF coordinator | Local mock contract | Returns randomness and triggers winner selection |

The admin is not a casino operator with complete control. The admin cannot choose the winner or take the prize money.

## 2. Prepare CMD

Open Command Prompt in the project directory:

```cmd
cd /d C:\KHALID\code\Sylani\Lottery\foundry-smart-contract-lottery-cu
set "PATH=%USERPROFILE%\.foundry\bin;%PATH%"
set "RPC=http://127.0.0.1:8545"
set "RAFFLE=0x4AAab32A4A4cFA7ec38757e92cd0A867AB28A307"
```

See every function exposed by the contract:

```cmd
forge inspect src/Raffle.sol:Raffle methods
```

Remember:

- `cast call` reads data and does not change blockchain state.
- `cast send` sends a transaction and changes blockchain state.
- Read functions do not need a private key.
- Transactions need the private key of the account performing the action.

## 3. Quick function ownership map

| Function | Who can call successfully? | Type | Purpose |
|---|---|---|---|
| `owner()` | Everyone | Read | Returns the current admin address |
| `transferOwnership(address)` | Current admin only | Transaction | Proposes a new admin |
| `acceptOwnership()` | Proposed new admin only | Transaction | Completes ownership transfer |
| `setCoordinator(address)` | Admin or current coordinator | Transaction | Changes the VRF coordinator |
| `enterRaffle()` | Any wallet | Payable transaction | Enters the lottery with enough ETH |
| `getEntranceFee()` | Everyone | Read | Returns the minimum entry fee |
| `getRaffleState()` | Everyone | Read | Returns `OPEN` or `CALCULATING` |
| `getNumberOfPlayers()` | Everyone | Read | Returns the current player count |
| `getPlayer(uint256)` | Everyone | Read | Returns a player at an index |
| `getRecentWinner()` | Everyone | Read | Returns the previous winner |
| `getLastTimeStamp()` | Everyone | Read | Returns the previous round timestamp |
| `getInterval()` | Everyone | Read | Returns the required waiting interval |
| `getNumWords()` | Everyone | Read | Returns how many random words are requested |
| `getRequestConfirmations()` | Everyone | Read | Returns required VRF confirmations |
| `checkUpkeep(bytes)` | Everyone | Read | Checks whether winner selection is ready |
| `performUpkeep(bytes)` | Everyone technically; intended for Automation | Transaction | Requests random words and starts calculation |
| `s_vrfCoordinator()` | Everyone | Read | Returns the configured VRF coordinator |
| `rawFulfillRandomWords(...)` | Configured VRF coordinator only | Transaction | Delivers randomness to the Raffle |

## 4. Admin functions

The admin for the current deployment is the MetaMask testing wallet:

```text
0x89516a81daF03bab6Ab8B770161729CC854267b0
```

### 4.1 `owner()` — verify the admin

Anyone can read the owner:

```cmd
cast call %RAFFLE% "owner()(address)" --rpc-url %RPC%
```

Expected result for the current deployment:

```text
0x89516a81daF03bab6Ab8B770161729CC854267b0
```

This proves that the Raffle was deployed and is owned by the MetaMask testing wallet.

### 4.2 `transferOwnership(address)` — propose a new admin

Only the current admin can call this successfully.

Conceptual command:

```cmd
cast send %RAFFLE% "transferOwnership(address)" NEW_ADMIN_ADDRESS --private-key %ADMIN_KEY% --rpc-url %RPC%
```

What happens:

1. The current admin proposes `NEW_ADMIN_ADDRESS`.
2. Ownership does not change immediately.
3. The proposed address must call `acceptOwnership()`.

Do not run this during normal lottery testing. It changes contract administration.

### 4.3 `acceptOwnership()` — new admin accepts

Only the address previously proposed through `transferOwnership` can call this successfully.

Conceptual command from the proposed new admin:

```cmd
cast send %RAFFLE% "acceptOwnership()" --private-key %NEW_ADMIN_KEY% --rpc-url %RPC%
```

After success, `owner()` returns the new admin address.

Do not run this during normal lottery testing.

### 4.4 `setCoordinator(address)` — change VRF coordinator

This changes which VRF coordinator is allowed to provide randomness.

Conceptual admin command:

```cmd
cast send %RAFFLE% "setCoordinator(address)" NEW_COORDINATOR_ADDRESS --private-key %ADMIN_KEY% --rpc-url %RPC%
```

Access rule:

- The current admin can call it.
- The currently configured VRF coordinator can also call it for supported migrations.
- A normal user cannot call it successfully.

Warning: setting a wrong coordinator can break winner fulfillment. Do not run this during the normal test scenario.

## 5. What the admin cannot do

The contract does not give the admin functions for:

- Selecting a specific winner.
- Changing the generated random number.
- Withdrawing the Raffle pot.
- Removing a player.
- Pausing or unpausing the Raffle.
- Changing the entry fee after deployment.
- Changing the interval after deployment.
- Resetting a round manually.

The entry fee and interval are immutable constructor settings. Winner selection and reset occur through the VRF fulfillment flow.

## 6. Normal user functions

The three normal users in the testing scenario are separate Anvil accounts:

```text
User 1: 0x70997970C51812dc3A010C7d01b50e0d17dc79C8
User 2: 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC
User 3: 0x90F79bf6EB2c4f870365E785982E1f101E93b906
```

### 6.1 `enterRaffle()` — enter the lottery

This is the main normal-user transaction. It has no function argument, but the wallet must send at least the entry fee.

Example with User 1:

```cmd
set "USER1_KEY=0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d"
cast send %RAFFLE% "enterRaffle()" --value 0.01ether --private-key %USER1_KEY% --rpc-url %RPC%
```

Successful result:

```text
status: 1 (success)
```

The contract then:

1. Adds the sender address to the player array.
2. Keeps the entry ETH in the Raffle pot.
3. Emits `RaffleEnter(player)`.

The call fails when:

- The payment is less than the entry fee: `Raffle__SendMoreToEnterRaffle`.
- The Raffle is calculating a winner: `Raffle__RaffleNotOpen`.

### 6.2 `getEntranceFee()` — read ticket price

```cmd
cast call %RAFFLE% "getEntranceFee()(uint256)" --rpc-url %RPC%
```

Expected current result:

```text
10000000000000000
```

That is `0.01 ETH` in wei.

### 6.3 `getRaffleState()` — read current status

```cmd
cast call %RAFFLE% "getRaffleState()(uint8)" --rpc-url %RPC%
```

Values:

```text
0 = OPEN
1 = CALCULATING
```

A user should enter only while the state is `0`.

### 6.4 `getNumberOfPlayers()` — read player count

```cmd
cast call %RAFFLE% "getNumberOfPlayers()(uint256)" --rpc-url %RPC%
```

This returns the number of valid entries in the current round.

### 6.5 `getPlayer(uint256)` — read a player

Read the first player at index `0`:

```cmd
cast call %RAFFLE% "getPlayer(uint256)(address)" 0 --rpc-url %RPC%
```

Read the second player at index `1`:

```cmd
cast call %RAFFLE% "getPlayer(uint256)(address)" 1 --rpc-url %RPC%
```

An index that does not exist causes a revert.

### 6.6 `getRecentWinner()` — read the winner

```cmd
cast call %RAFFLE% "getRecentWinner()(address)" --rpc-url %RPC%
```

Before the first completed round it normally returns the zero address. After fulfillment it returns the winner's address.

### 6.7 Other read functions available to users

Required waiting interval:

```cmd
cast call %RAFFLE% "getInterval()(uint256)" --rpc-url %RPC%
```

Last round timestamp:

```cmd
cast call %RAFFLE% "getLastTimeStamp()(uint256)" --rpc-url %RPC%
```

Number of requested random words:

```cmd
cast call %RAFFLE% "getNumWords()(uint256)" --rpc-url %RPC%
```

Required request confirmations:

```cmd
cast call %RAFFLE% "getRequestConfirmations()(uint256)" --rpc-url %RPC%
```

Configured coordinator:

```cmd
cast call %RAFFLE% "s_vrfCoordinator()(address)" --rpc-url %RPC%
```

## 7. Automation functions

### 7.1 `checkUpkeep(bytes)` — check readiness

Anyone can read this function because it does not change state:

```cmd
cast call %RAFFLE% "checkUpkeep(bytes)(bool,bytes)" 0x --rpc-url %RPC%
```

It returns `true` only when all of these conditions are true:

1. The Raffle is `OPEN`.
2. The configured interval has passed.
3. At least one player exists.
4. The Raffle has an ETH balance.

### 7.2 `performUpkeep(bytes)` — request randomness

The function is intended for Chainlink Automation, but the current contract does not restrict it to a special automation address. Any account can submit the transaction when `checkUpkeep` is true.

Local testing example:

```cmd
set "AUTOMATION_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80"
cast send %RAFFLE% "performUpkeep(bytes)" 0x --private-key %AUTOMATION_KEY% --rpc-url %RPC%
```

It does not directly choose the winner. It:

1. Rechecks upkeep conditions.
2. Changes the state to `CALCULATING`.
3. Requests randomness from the VRF coordinator.
4. Emits `RequestedRaffleWinner(requestId)`.

If conditions are not ready, it reverts with `Raffle__UpkeepNotNeeded`.

## 8. VRF coordinator functions

### 8.1 `rawFulfillRandomWords(uint256,uint256[])`

This function is visible in the ABI, but a normal user or admin cannot successfully call it directly. The contract checks that `msg.sender` is the configured VRF coordinator.

An unauthorized call reverts with `OnlyCoordinatorCanFulfill`.

The configured coordinator calls it with:

- The request ID.
- One or more random words.

It then invokes the internal `fulfillRandomWords` function in `Raffle.sol`.

### 8.2 Internal `fulfillRandomWords`

This internal function does not appear as a directly callable Remix/Foundry button. It:

1. Calculates `randomWord % numberOfPlayers`.
2. Stores the selected winner.
3. Clears the player array.
4. Changes the state back to `OPEN`.
5. Updates the timestamp.
6. Emits `WinnerPicked(winner)`.
7. Sends the complete Raffle balance to the winner.

## 9. Recommended actions by role

### Admin/deployer

During normal testing, the admin should only:

- Deploy the contract.
- Verify `owner()`.
- Confirm the configured coordinator.
- Keep the testing private key secure.

The admin should not change ownership or coordinator during the lottery-flow test.

### Normal users

Normal users should:

- Read the entry fee and current state.
- Enter with `0.01 ETH` while the Raffle is open.
- Confirm that their address appears in the player list.
- Read the recent winner after the round completes.

### Automation

Automation should:

- Read `checkUpkeep`.
- Call `performUpkeep` only when the returned boolean is `true`.

### VRF coordinator

The coordinator should:

- Receive the randomness request.
- Return randomness through `rawFulfillRandomWords`.

## 10. Simple permission test cases

| Test | Caller | Function | Expected result |
|---|---|---|---|
| Read owner | Any user | `owner()` | Current MetaMask admin address |
| Enter correctly | Anvil user | `enterRaffle()` with `0.01 ETH` | Success |
| Enter with low fee | Anvil user | `enterRaffle()` with `0.001 ETH` | Revert |
| Transfer ownership | Anvil user | `transferOwnership(...)` | Revert: only owner |
| Transfer ownership | MetaMask admin | `transferOwnership(...)` | Proposal created |
| Accept ownership | Random user | `acceptOwnership()` | Revert |
| Change coordinator | Anvil user | `setCoordinator(...)` | Revert |
| Read upkeep | Any user | `checkUpkeep(0x)` | `true` or `false` based on state |
| Perform early upkeep | Any account | `performUpkeep(0x)` | Revert: upkeep not needed |
| Perform ready upkeep | Automation account | `performUpkeep(0x)` | Success and state becomes calculating |
| Fulfill randomness | Normal user | `rawFulfillRandomWords(...)` | Revert: only coordinator |
| Fulfill randomness | VRF coordinator | `rawFulfillRandomWords(...)` | Winner selected and round reset |

For the complete multi-user lottery procedure, follow `TESTING_GUIDE.md`.
