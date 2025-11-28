# BriVault - Findings Report

# Table of contents

- ## [Contest Summary](#contest-summary)
- ## [Results Summary](#results-summary)
- ## High Risk Findings
  - ### [H-01. Shares are never minted to receiver specified making them unable to join the event](#H-01)
  - ### [H-02. Multiple Joins from the same user dilutes the reward and could lock the funds inside the vault.](#H-02)
- ## Medium Risk Findings
  - ### [M-01. Canceling participation locks funds inside the protocol.](#M-01)

# <a id='contest-summary'></a>Contest Summary

### Sponsor: First Flight #52

### Dates: Nov 6th, 2025 - Nov 13th, 2025

[See more contest details here](https://codehawks.cyfrin.io/c/2025-11-brivault)

# <a id='results-summary'></a>Results Summary

### Number of findings:

- High: 2
- Medium: 1
- Low: 0

# High Risk Findings

## <a id='H-01'></a>H-01. Shares are never minted to receiver specified making them unable to join the event

# In `briVault.sol::deposit`  does not mints erc4626 vault shares to receiver making them unable to join the event.

## Description

When `msg.sender` calls the `briVault::deposit` function then according the documentation of the contract it must mint shares to the receiver as specified in the parameter but it mints them to msg.sender restricting them from joining the event.

- Normally, receiver must receive the shares as stakeShares to their account as they are designated receiver of the share tokens.

- However, when user deposits then the `msg.sender` of the function gets the share tokens which does not align with the documentation of the contract where receiver should receive the tokens on depositing the underlying assets to the vault.

```Solidity


  uint256 stakeAsset = assets - fee;

  stakedAsset[receiver] = stakeAsset;
  uint256 participantShares = _convertToShares(stakeAsset);

  IERC20(asset()).safeTransferFrom(
            msg.sender,
            participationFeeAddress,
           fee
    );
IERC20(asset()).safeTransferFrom(msg.sender, address(this), stakeAsset);

//   @audit HIGH mints shares to msg.sender but not to the receiver of the share
 _mint(msg.sender, participantShares);


```

## Risk : HIGH

**Likelihood**: HIGH

- Reason 1 : Happens everytime when deposit is called

- Reason 2 : receiver does not have any other way to receive shares from the vault other deposit

**Impact**: HIGH

- Impact 1 : Makes users unable to join the event

## Proof of Concept

Add the following test function snippet to the `briVault.t.sol`

```Solidity
  function test_deposit_POC() public {
        address newUser = makeAddr("newUser");
        vm.startPrank(user1);
        mockToken.approve(address(briVault), 5 ether);
        briVault.deposit(5 ether, newUser);
        vm.stopPrank();

        // user 1 has zero shares
        assertEq(briVault.balanceOf(newUser), 0); // receives 0 shares but should have received shares
        assertEq(briVault.balanceOf(user1), 4925e15); // msg.sender gets shares minted after 3% fee deduction
    }
```

## Recommended Mitigation

In `briVault::deposit` change the following line of code

```diff
-  _mint(msg.sender, participantShares);
+  _mint(receiver, participantShares);
```

## <a id='H-02'></a>H-02. Multiple Joins from the same user dilutes the reward and could lock the funds inside the vault.

# User's being able to join multiple times on single deposit invlates the reward.

## Description

When user has deposited once, they can easily join the event for every country in the list rising their chance of winning the event. But, dilutes the reward and locks the fund inside of the protocol.

- If more then one player has joined the event and after the winning country is decided user must get entire reward based his shares.

- However when joining the event, contract does not check whether the user has already the join the evenr or not resulting in same user on single deposit joining multiple times which eventually inflates the rewards resulting in imporoper distribution of shares.

```Solidity
// @audit no check for whether the user has already joined the event before
    function joinEvent(uint256 countryId) public {
       // ...
       userToCountry[msg.sender] = teams[countryId];  // Overwrites to current country
       uint256 participantShares = balanceOf(msg.sender);  // Minted shares after deposit
       userSharesToCountry[msg.sender][countryId] = participantShares;  // Sets for provided countryId

    usersAddress.push(msg.sender);  // <-- NO DUPLICATE CHECK! Adds user1 AGAIN each time
    // ... emit, increment counters ...
}
```

## Risk 

**Likelihood**: HIGH

- Can Happen everytime when someone joins the event

- Can dilute the amount of rewards by almost 1/48 times.

**Impact**:

- Improper rewards is received by the winner.

- Even if the malicious actor does not get anything, funds get locked inside the protocol with no way to exit.

## Proof of Concept

Add this test in `briVault.t.sol` . This POC shows how shares are diluted when a single user on a single deposit is allowed to join the event multiple time

```Solidity
function test_multipleJoinsManipulatesReward() public {
        // owner sets the countries
        vm.startPrank(owner);
        briVault.setCountry(countries);
        vm.stopPrank();

        // malicious user joins for all countries
        vm.startPrank(user1);
        mockToken.approve(address(briVault), 5 ether);
        briVault.deposit(5 ether, user1);
        for (uint256 i = 0; i < countries.length; ++i) {
            briVault.joinEvent(i); // can join every country rising the chances of wining
        }
        vm.stopPrank();

        // user2 joins for non winning country
        vm.startPrank(user2);
        mockToken.approve(address(briVault), 5 ether);
        briVault.deposit(5 ether, user2);
        briVault.joinEvent(2); // country index
        vm.stopPrank();

        // user3 joins for the winning country
        vm.startPrank(user3);
        mockToken.approve(address(briVault), 5 ether);
        uint256 user3Shares = briVault.deposit(5 ether, user3);
        briVault.joinEvent(3); // country index
        vm.stopPrank();

        vm.warp(eventEndDate + 2 seconds);

        vm.prank(owner);
        briVault.setWinner(3);

        // Technically if user3 is the only winner than the user3 must own entire TVL
        uint256 expectedReward = mockToken.balanceOf(address(briVault));

        // Diluted calc (via helper)
        uint256 withdrawableAmount = assetsToWithdraw(user3Shares);

        uint256 user3Before = mockToken.balanceOf(user3);
        vm.prank(user3);
        briVault.withdraw();

        vm.prank(user3);
        briVault.withdraw();
        uint256 withdrawnAmt = mockToken.balanceOf(user3) - user3Before;

        assertEq(withdrawableAmount, withdrawnAmt);
        assert(withdrawnAmt != expectedReward); // not same as expected
        assertApproxEqAbs(expectedReward, withdrawnAmt, 15e18); // diluted by almost 15 ether (14.47...)
    }
```

## Recommended Mitigation

As recommended mitigation do not allow any user to rejoin the event and also if the user address is already in the usersAddress array then don't push it to the array.

```diff
+ mapping(address => bool) public hasUserJoined;

+ modifier hasNotJoined(address user) {
+   if (hasUserJoined[user]) {
+     revert AlreadyJoined();
+   }
+        _;
+   hasUserJoined[user] = true;  // Set AFTER successful join (avoids partial state)
+   }

- function joinEvent(uint256 countryId))public {
+ function joinEvent(uint256 countryId) public hasNotJoined(msg.sender) {
       // ...
    userToCountry[msg.sender] = teams[countryId];
    ...
  }

  // on cancel allow user to join again
+ function cancelParticipation() public {
       // ...

        // Reset hasJoin for user to rejoin the event
+    hasUserJoined[msg.sender] = false;
   ...
}
```

# Medium Risk Findings

## <a id='M-01'></a>M-01. Canceling participation locks funds inside the protocol.

# When a user cancels his participation, user address from the `userAddresses` array is not removed and `userSharesToCountry` is not set to zero resulting in funds being locked in the protocol.

## Description

When user calls  `briVault::cancelParticipation` than at no point in the entire function the user address from the `usersAddress`  array which is used in calculation of `totalWinnerShares` in the the function `briVault::_getWinnerShares` is removed resulting in wrong amount calculation for reward distribution and ultimately lock funds in the protocol

- When a user cancels their participation, then they must not be able to get the reward as well as protocol should not consider them during the reward calculation.

- However, when user cancels there participation then their address is not removed from the `usersAddress` array and also not from the `userSharesToCountry` mapping resulting in error calculation

  ```Solidity
  // @audit not updating usersAddress array as well as userSharesToCountry mapping
  function cancelParticipation() public {
          ...
      }

  //  @audit when calculating winner shares it includes every address from usersAddress array and userSharesToCountry mapping
   function _getWinnerShares() internal returns (uint256) {
          for (uint256 i = 0; i < usersAddress.length; ++i) { // <<
              address user = usersAddress[i]; // <<
              totalWinnerShares += userSharesToCountry[user][winnerCountryId]; // <<
          }
          return totalWinnerShares;
      }
  ```

## Risk

**Likelihood**: HIGH

- Happens everytime when user cancels their participation

  <br />

**Impact**: HIGH

- Wrong calculation of rewards

- Funds being locked in the protocol with no way to exit

## Proof of Concept

In this POC, when User1 cancels the participation, then total winning shares get influenced by his amount of shares as they were removed from the usersAddress array and userSharesToCountry mapping resulting in wrong calculation of rewards.

```Solidity
    function test_cancelParticipationPOC() public {
        vm.startPrank(owner);
        briVault.setCountry(countries);
        vm.stopPrank();

        // user1 deposits to the vault
        vm.startPrank(user1);
        mockToken.approve(address(briVault), 5 ether);
        uint256 sharesOfUser1 = briVault.deposit(5 ether, user1);
        vm.stopPrank();

        // user2 deposits to the vault
        vm.startPrank(user2);
        mockToken.approve(address(briVault), 5 ether);
        uint256 sharesOfUser2 = briVault.deposit(5 ether, user2);
        vm.stopPrank();

        // user3 deposits to the vault
        vm.startPrank(user3);
        mockToken.approve(address(briVault), 5 ether);
        uint256 sharesOfUser3 = briVault.deposit(5 ether, user3);
        vm.stopPrank();

        // user1 joins the event
        vm.prank(user1);
        briVault.joinEvent(1);

        // user2 joins the event
        vm.prank(user2);
        briVault.joinEvent(1);

        // user3 joins the event
        vm.prank(user3);
        briVault.joinEvent(1);

        uint256 vaultBalanceBeforeCancel = mockToken.balanceOf(
            address(briVault)
        );

        // user1 cancel his participation to the event
        vm.prank(user1);
        briVault.cancelParticipation();
        uint256 vaultBalanceAfterCancel = mockToken.balanceOf(
            address(briVault)
        );

        // time traveling to end of the event
        vm.warp(eventEndDate + 2 seconds);
        vm.prank(owner);
        briVault.setWinner(1);

        // user two withdraws
        vm.prank(user2);
        briVault.withdraw();

        // user3 withdraw
        vm.prank(user3);
        briVault.withdraw();

        // both of them getting equal amount after withdrawals as two active winners
        assertEq(
            getAssetToWithdraw(sharesOfUser2),
            getAssetToWithdraw(sharesOfUser3)
        );

        // ideal split of the total winning shares: vaultBalanceAfterCancel / 2 (two active winners)
        uint256 idealHalf = Math.ceilDiv(vaultBalanceAfterCancel, 2);

        // ideal half is not equal to amount withdraw as influenced by user1 shares which was never removed
        assert(idealHalf != getAssetToWithdraw(sharesOfUser2));
    }
```

## Recommended Mitigation

Make following changes to the `cancelParticiaption` function which enforces deleting user address from the usersAddress array and shares from the userSharesToCountry mapping

```diff
    function cancelParticipation() public {
       ...

        // Remove user from usersAddress array
+       for (uint256 i = 0; i < usersAddress.length; ++i) {
+            if (usersAddress[i] == msg.sender) {
+                usersAddress[i] = usersAddress[usersAddress.length - 1];
+                usersAddress.pop();
+                break;
+            }
+        }

+        string memory country = userToCountry[msg.sender];
+       userToCountry[msg.sender] = "";
       // removing the user shares to country and setting it to zero
+       for (uint256 i = 0; i < teams.length; ++i) {
+            if (
+                keccak256(abi.encodePacked(teams[i])) ==
+               keccak256(abi.encodePacked(country))
+           ) {
+               userSharesToCountry[msg.sender][i] = 0;
+               break;
+           }
+      }

       uint256 shares = balanceOf(msg.sender);
...
    }
```
