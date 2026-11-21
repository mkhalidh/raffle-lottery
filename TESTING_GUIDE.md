# Raffle Manual Testing Guide (Anvil + CMD)

This guide tests the Raffle like a real user, without a webpage and without changing the Solidity code. Windows Command Prompt (`cmd.exe`) is used as the interface.

## 1. Scenario

We will simulate one complete lottery round with these roles:

| Role | Account | Responsibility |
|---|---|---|
| Admin/deployer | MetaMask testing wallet | Owns and deployed the Raffle contract |
| User 1 | Anvil account 1 | Buys one lottery entry |
| User 2 | Anvil account 2 | Buys one lottery entry |
| User 3 | Anvil account 3 | Buys one lottery entry |
| Automation | Anvil account 0 | Simulates Chainlink Automation calling `performUpkeep` |
| VRF coordinator | Local mock contract | Simulates Chainlink returning randomness |

Important facts about the admin:

- The admin cannot manually select the winner.
- The admin cannot withdraw the lottery pot through this contract.
- The inherited owner functions only manage ownership and the VRF coordinator.
- Winner selection is based on the random number returned by the VRF coordinator.





set "RPC=http://127.0.0.1:8545"
set "RAFFLE=0x4AAab32A4A4cFA7ec38757e92cd0A867AB28A307"

set "USER1_KEY=0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d"
set "USER2_KEY=0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a"
set "USER3_KEY=0x7c852118294e51e653712a81e05800f419141751be58f605c371e15141b007a6"

## 2. Expected complete result

Three users will each enter with `0.01 ETH`:

```text
User 1: 0.01 ETH
User 2: 0.01 ETH
User 3: 0.01 ETH
-----------------
Pot:    0.03 ETH
```

After the interval passes:

1. Automation requests a random number.
2. The Raffle changes from `OPEN` to `CALCULATING`.
3. The mock VRF coordinator returns randomness.
4. One of the three users wins the complete `0.03 ETH` pot.
5. The player list becomes empty.
6. The Raffle returns to `OPEN` for the next round.

## 3. Current local deployment

These addresses belong to the current Anvil session:

```text
Admin/deployer: 0x89516a81daF03bab6Ab8B770161729CC854267b0
Raffle:         0x4AAab32A4A4cFA7ec38757e92cd0A867AB28A307
VRF mock:       0x2EB02906AF09dFfa697fbb9553d6CB4Fa50c484f
Chain ID:       31337
RPC URL:        http://127.0.0.1:8545
```

Anvil stores everything in memory. If Anvil stops or restarts, this deployment disappears. Redeploy the contracts and replace `RAFFLE` and `VRF` below with the new addresses.

## 4. Open CMD and prepare variables

Open Command Prompt in the project directory:

```cmd
cd /d C:\KHALID\code\Sylani\Lottery\foundry-smart-contract-lottery-cu
```

Make Foundry commands available in this CMD window:

```cmd
set "PATH=%USERPROFILE%\.foundry\bin;%PATH%"
```

Confirm that Foundry and the local blockchain are available:

```cmd
forge --version
cast chain-id --rpc-url http://127.0.0.1:8545
```

Expected chain ID:

```text
31337
```

Set reusable variables:

```cmd
set "RPC=http://127.0.0.1:8545"
set "RAFFLE=0x4AAab32A4A4cFA7ec38757e92cd0A867AB28A307"
set "VRF=0x2EB02906AF09dFfa697fbb9553d6CB4Fa50c484f"
set "ADMIN=0x89516a81daF03bab6Ab8B770161729CC854267b0"
```

`ADMIN` is the MetaMask testing wallet that deployed and owns the current Raffle. Normal entry tests do not need its private key. If an admin-only transaction or a fresh deployment is required, load `PRIVATE_KEY` from the Git-ignored `.env` into this CMD window:

```cmd
for /f "tokens=1,* delims==" %A in (.env) do @if /I "%A"=="PRIVATE_KEY" set "ADMIN_KEY=%B"
```

Do not print, screenshot, or commit `%ADMIN_KEY%`. Close the CMD window after admin operations to clear its temporary variables.

Set the public Anvil testing accounts. These keys are generated from Anvil's public development mnemonic and must never be used on a real network.

```cmd
set "AUTOMATION_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80"

set "USER1=0x70997970C51812dc3A010C7d01b50e0d17dc79C8"
set "USER1_KEY=0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d"

set "USER2=0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC"
set "USER2_KEY=0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a"

set "USER3=0x90F79bf6EB2c4f870365E785982E1f101E93b906"
set "USER3_KEY=0x7c852118294e51e653712a81e05800f419141751be58f605c371e15141b007a6"
```

## 5. See the functions (Remix equivalent)

Remix creates buttons from the ABI. Foundry shows the same functions with:

```cmd
forge inspect src/Raffle.sol:Raffle methods
```

The main user functions are:

| Function | Type | Purpose |
|---|---|---|
| `enterRaffle()` | Payable transaction | Enter by sending at least `0.01 ETH` |
| `getEntranceFee()` | Read | Read the minimum ticket price |
| `getRaffleState()` | Read | `0 = OPEN`, `1 = CALCULATING` |
| `getNumberOfPlayers()` | Read | Read the current number of players |
| `getPlayer(index)` | Read | Read a player at a specific index |
| `getRecentWinner()` | Read | Read the winner of the previous round |
| `checkUpkeep(bytes)` | Read | Check whether winner selection can start |
| `performUpkeep(bytes)` | Transaction | Ask VRF for a random winner |

In terminal commands:

- `cast call` is equivalent to a blue Remix read button.
- `cast send` is equivalent to an orange Remix transaction button.
- `--value` is equivalent to Remix's Value field.
- `--private-key` selects the wallet that confirms the transaction.

## 6. Test cases

Run these test cases in order. Do not repeat an entry command unless you intentionally want the same address to buy another entry.

### TC-01: Verify the admin/deployer

Command:

```cmd
cast call %RAFFLE% "owner()(address)" --rpc-url %RPC%
```

Expected result (it must match `%ADMIN%`):

```text
0x89516a81daF03bab6Ab8B770161729CC854267b0
```

Pass condition: the returned owner matches the MetaMask testing wallet that deployed the contract.

### TC-02: Verify initial configuration

Read the entry fee:

```cmd
cast call %RAFFLE% "getEntranceFee()(uint256)" --rpc-url %RPC%
```

Expected result:

```text
10000000000000000
```

That value is `0.01 ETH` expressed in wei.

Read the interval:

```cmd
cast call %RAFFLE% "getInterval()(uint256)" --rpc-url %RPC%
```

Expected result:

```text
30
```

Read the Raffle state and player count:

```cmd
cast call %RAFFLE% "getRaffleState()(uint8)" --rpc-url %RPC%
cast call %RAFFLE% "getNumberOfPlayers()(uint256)" --rpc-url %RPC%
```

Expected results before any entry:

```text
State:   0
Players: 0
```

Pass condition: the Raffle is `OPEN` and has no players.

### TC-03: Reject an entry with insufficient ETH

Use `cast call` to simulate an invalid transaction without spending gas:

```cmd
cast call %RAFFLE% "enterRaffle()" --value 0.001ether --from %USER1% --rpc-url %RPC%
```

Expected result: the call reverts with `Raffle__SendMoreToEnterRaffle` or its encoded custom-error data.

Verify that the invalid user was not added:

```cmd
cast call %RAFFLE% "getNumberOfPlayers()(uint256)" --rpc-url %RPC%
```

Expected result:

```text
0
```

Pass condition: insufficient payment is rejected and the state remains unchanged.

### TC-04: Enter three users

User 1 enters:

```cmd
cast send %RAFFLE% "enterRaffle()" --value 0.01ether --private-key %USER1_KEY% --rpc-url %RPC%
```

User 2 enters:

```cmd
cast send %RAFFLE% "enterRaffle()" --value 0.01ether --private-key %USER2_KEY% --rpc-url %RPC%
```

User 3 enters:

```cmd
cast send %RAFFLE% "enterRaffle()" --value 0.01ether --private-key %USER3_KEY% --rpc-url %RPC%
```

Each transaction should show:

```text
status: 1 (success)
```

If `status` is `0`, the transaction failed. Read the accompanying error before continuing.

### TC-05: Verify all entries and the pot

Read the player count:

```cmd
cast call %RAFFLE% "getNumberOfPlayers()(uint256)" --rpc-url %RPC%
```

Expected result:

```text
3
```

Read each player:

```cmd
cast call %RAFFLE% "getPlayer(uint256)(address)" 0 --rpc-url %RPC%
cast call %RAFFLE% "getPlayer(uint256)(address)" 1 --rpc-url %RPC%
cast call %RAFFLE% "getPlayer(uint256)(address)" 2 --rpc-url %RPC%
```

Expected order:

```text
Index 0: 0x70997970C51812dc3A010C7d01b50e0d17dc79C8
Index 1: 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC
Index 2: 0x90F79bf6EB2c4f870365E785982E1f101E93b906
```

Read the pot:

```cmd
cast balance %RAFFLE% --ether --rpc-url %RPC%
```

Expected result:

```text
0.030000000000000000
```

Pass condition: there are exactly three players and the pot contains `0.03 ETH`.

### TC-06: Check upkeep before and after the interval

Check whether upkeep is ready:

```cmd
cast call %RAFFLE% "checkUpkeep(bytes)(bool,bytes)" 0x --rpc-url %RPC%
```

If less than 30 seconds have passed since deployment or the previous round, the first returned value should be `false`.

Advance the local blockchain clock and mine one block:

```cmd
cast rpc evm_increaseTime 31 --rpc-url %RPC%
cast rpc evm_mine --rpc-url %RPC%
```

Check again:

```cmd
cast call %RAFFLE% "checkUpkeep(bytes)(bool,bytes)" 0x --rpc-url %RPC%
```

Expected first returned value:

```text
true
```

Pass condition: upkeep becomes true only when time, state, players, and balance conditions are all satisfied.

### TC-07: Request a random winner

Call `performUpkeep` from the Automation testing account:

```cmd
cast send %RAFFLE% "performUpkeep(bytes)" 0x --private-key %AUTOMATION_KEY% --rpc-url %RPC%
```

Copy the transaction hash from the output. Check its receipt if needed:

```cmd
cast receipt PASTE_TRANSACTION_HASH_HERE --rpc-url %RPC%
```

Expected results:

- Transaction status is `1`.
- A `RequestedRaffleWinner` event is emitted.
- The event's second topic (`topics[1]`) is the request ID.
- The Raffle changes to `CALCULATING`.

Verify the state:

```cmd
cast call %RAFFLE% "getRaffleState()(uint8)" --rpc-url %RPC%
```

Expected result:

```text
1
```

### TC-08: Reject new entries while calculating

Simulate another entry while the state is `CALCULATING`:

```cmd
cast call %RAFFLE% "enterRaffle()" --value 0.01ether --from %USER1% --rpc-url %RPC%
```

Expected result: the call reverts with `Raffle__RaffleNotOpen` or its encoded custom-error data.

Pass condition: no player can enter while a winner is being calculated.

### TC-09: Simulate Chainlink VRF fulfillment

In the `performUpkeep` receipt, find `RequestedRaffleWinner`. Copy `topics[1]`, including its `0x` prefix. It is a 32-byte hexadecimal request ID.

Set it in CMD:

```cmd
set "REQUEST_ID=PASTE_TOPICS_1_VALUE_HERE"
```

Ask the local mock coordinator to fulfill the request:

```cmd
cast send %VRF% "fulfillRandomWords(uint256,address)" %REQUEST_ID% %RAFFLE% --private-key %AUTOMATION_KEY% --rpc-url %RPC%
```

Expected result:

```text
status: 1 (success)
```

This command is only needed locally. On a real supported network, Chainlink VRF nodes perform this step.

### TC-10: Verify the winner, payout, and reset

Read the winner:

```cmd
cast call %RAFFLE% "getRecentWinner()(address)" --rpc-url %RPC%
```

The result must match one of:

```text
%USER1%
%USER2%
%USER3%
```

Read the final state:

```cmd
cast call %RAFFLE% "getRaffleState()(uint8)" --rpc-url %RPC%
cast call %RAFFLE% "getNumberOfPlayers()(uint256)" --rpc-url %RPC%
cast balance %RAFFLE% --ether --rpc-url %RPC%
```

Expected results:

```text
State:            0 (OPEN)
Number of players: 0
Contract balance:  0 ETH
```

Check the three user balances:

```cmd
cast balance %USER1% --ether --rpc-url %RPC%
cast balance %USER2% --ether --rpc-url %RPC%
cast balance %USER3% --ether --rpc-url %RPC%
```

The winning user's balance receives the pot. Exact balances also include gas costs, so compare the winner address and the direction of the balance change rather than expecting a perfectly round final balance.

Pass condition: a valid player wins, the complete pot is transferred, players are cleared, and the Raffle reopens.

### TC-11: Confirm that a new round can start

Enter User 1 again:

```cmd
cast send %RAFFLE% "enterRaffle()" --value 0.01ether --private-key %USER1_KEY% --rpc-url %RPC%
```

Verify:

```cmd
cast call %RAFFLE% "getNumberOfPlayers()(uint256)" --rpc-url %RPC%
cast balance %RAFFLE% --ether --rpc-url %RPC%
```

Expected results:

```text
Players: 1
Pot:     0.01 ETH
```

Pass condition: the contract accepts entries after the previous round resets.

## 7. Test result checklist

Use this checklist while testing:

```text
[ ] TC-01 Admin/owner matches the MetaMask deployer
[ ] TC-02 Initial fee, interval, state, and player count are correct
[ ] TC-03 Entry below 0.01 ETH is rejected
[ ] TC-04 Three valid users enter successfully
[ ] TC-05 Three addresses and the 0.03 ETH pot are correct
[ ] TC-06 Upkeep changes from false to true after the interval
[ ] TC-07 performUpkeep changes the state to CALCULATING
[ ] TC-08 Entry during CALCULATING is rejected
[ ] TC-09 Mock VRF fulfills the request successfully
[ ] TC-10 Winner receives the pot and the Raffle resets
[ ] TC-11 A new round accepts entries
```

## 8. Automated Foundry tests

The repository also contains automated unit and staging tests. Run them separately from the manual scenario:

```cmd
forge test -vvv
```

Expected summary for the current project:

```text
16 tests passed
0 failed
0 skipped
```

Manual testing proves the user flow on a running blockchain. Automated testing quickly checks many success and failure paths in isolated test environments. Both are useful and neither completely replaces the other.

## 9. Common problems

### `forge` or `cast` is not recognized

Run:

```cmd
set "PATH=%USERPROFILE%\.foundry\bin;%PATH%"
```

This updates PATH only for the current CMD window.

### Connection refused on port 8545

Anvil is not running. Start it in a separate CMD window:

```cmd
anvil --disable-code-size-limit
```

Starting a fresh Anvil instance erases the old local deployment. Redeploy and update the addresses in the variables.

### Contract address returns `0x` code

Check:

```cmd
cast code %RAFFLE% --rpc-url %RPC%
```

If the result is only `0x`, no contract exists at that address on the current Anvil instance. The usual cause is that Anvil was restarted after deployment.

### `Raffle__SendMoreToEnterRaffle`

The transaction sent less than `0.01 ETH`. Include:

```text
--value 0.01ether
```

### `Raffle__UpkeepNotNeeded`

At least one condition is missing: 30 seconds have not passed, there are no players, the contract has no ETH, or the Raffle is not open.

### `Raffle__RaffleNotOpen`

The Raffle is currently calculating a winner. Complete the mock VRF fulfillment before trying to enter again.

### `InsufficientBalance` during mock VRF fulfillment

This refers to the VRF subscription's mock LINK balance, not the Raffle's ETH prize pot. Set the subscription ID obtained from `SubscriptionCreated`, add `100` mock LINK, and then retry the same pending request ID:

```cmd
cast send %VRF% "fundSubscription(uint256,uint256)" %SUB_ID% 100000000000000000000 --private-key %AUTOMATION_KEY% --rpc-url %RPC%
```

A reverted fulfillment does not remove the players or prize because the whole transaction is rolled back.

### Never use these Anvil keys on a real network

The Anvil keys in this guide are public development keys. Anyone can control them. Use them only on local Anvil chain ID `31337`.
