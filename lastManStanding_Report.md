# Last Man Standing - Findings Report

# Table of contents
- ## [Contest Summary](#contest-summary)
- ## [Results Summary](#results-summary)

- ## Medium Risk Findings
    - ### [M-01. NO ONE IS ABLE TO CLAIM THE THRONE](#M-01)
    - ### [M-02. NO PAYOUT TO THE PREVIOUS KING !!](#M-02)



# <a id='contest-summary'></a>Contest Summary

### Sponsor: First Flight #45

### Dates: Jul 31st, 2025 - Aug 7th, 2025

[See more contest details here](https://codehawks.cyfrin.io/c/2025-07-last-man-standing)

# <a id='results-summary'></a>Results Summary

### Number of findings:
- High: 0
- Medium: 2
- Low: 0



    
# Medium Risk Findings

## <a id='M-01'></a>M-01. NO ONE IS ABLE TO CLAIM THE THRONE            



# In `Game.sol`  No one is able to claim the throne due logical error

## Description&#x20;

A critical logical error in the `Game.sol::claimThrone` function prevents any user from successfully claiming the throne effectively making the game unplayable.

### Root Cause

This condition **allows only the current king to proceed**, which is the **opposite** of the intended logic. According to the game rules, **the current king should NOT be allowed to reclaim the throne**. The check should prevent re-claims by the same address, not enforce them.

As a result:

* When the contract is first deployed (`currentKing == address(0)`), **any attempt** to claim the throne fails because the user is **not** the king.

* Even when the throne has not been claimed yet, **no address can ever succeed**, because the check only allows the current king to proceed, which defeats the purpose.

```Solidity
 // @audit-issue high no one can claim the throne
       require(
  @>           msg.sender == currentKing,
            "Game: You are already the king. No need to re-claim."
        );
```

## Risk

**Likelihood**: HIGH

* Every time when someone is trying to claim the throne. Even when the king has never been set to a player

**Impact**: HIGH

* Makes the Game unplayable for everyone.

## Proof of Concept

This require stateme checks whether the user is a king, if so than only proceeds to further execution which is totally opposite of what protocol has intended to which not letting king to re claim the throne. In this case, it will revert with the error. Paste the following code inside the `Game.t.sol`

```Solidity
function testOnlyKingIsAbleToClaim() public {
        vm.prank(player1);
        vm.expectRevert("Game: You are already the king. No need to re-claim.");
        game.claimThrone{value: 10e18}();
    }
```

## Recommended Mitigation

Apply this changes to overcome the issue inside the `Game.sol::claimThrone` function.

```diff
       require(
-           msg.sender == currentKing,
+           msg.sender != currentKind,
            "Game: You are already the king. No need to re-claim."
        );
```

## <a id='M-02'></a>M-02. NO PAYOUT TO THE PREVIOUS KING !!            



# No payout made to the previos king when a new king claims the throne using `claimeThrone`  function

## Description

According to the protocolls description, when a new king claims the throne than a small payout has to be paid to previous king. But not only previous king is not getting paid, amount to be paid to previous king is also hardcoded to be 0 (zero)

* Normally, when next king claims the throne, previous king receives a small payout from next player's `claimFee`  &#x20;

* In this scenario, payout for previous king is not only not calculated and is zero through out the process but also all the funds is distributed to `platformFee` and `pot`

* MIssing transfer logic, no any low level call, transfer or send function call to the previous king's address for the payout.

* Can be considered fradulent if players expects reward.

```Solidity
function claimThrone() external payable gameNotEnded nonReentrant {
        require(
            msg.value >= claimFee,
            "Game: Insufficient ETH sent to claim the throne."
        );
        // @notice this line has been changed to msg.sender != currentKing (from original msg.sender == currentKing) to make the function work
        require(
            msg.sender != currentKing,
            "Game: You are already the king. No need to re-claim."
        );

        uint256 sentAmount = msg.value;
        // @ audit-high hardcoded value for previous king payout which will always be zero as it never updated through out the function
  @>    uint256 previousKingPayout = 0;
  
        uint256 currentPlatformFee = 0;
        uint256 amountToPot = 0;

        // Calculate platform fee
        currentPlatformFee = (sentAmount * platformFeePercentage) / 100;

        // Defensive check to ensure platformFee doesn't exceed available amount after previousKingPayout
        if (currentPlatformFee > (sentAmount - previousKingPayout)) {
            currentPlatformFee = sentAmount - previousKingPayout;
        }
  
  
  platformFeesBalance = platformFeesBalance + currentPlatformFee;
  ...
}
```

## Risk

**Likelihood**:

* Will happen everytime when some one claims the throne.

**Impact**:

* If players believe they will receive a reward upon being dethroned (as is standard in similar games), the lack of such payout could be **legally or ethically questionable**.

## Proof of Concept

Paste this test function inside `Game.t.sol`  for testing&#x20;

```Solidity
 function testNoIncreamentInPreviousKingsBalanceAfterNextClaim() public {
        vm.prank(player1);
        game.claimThrone{value: 1 ether}();
        uint256 player1BalanceBeforeNextClaim = address(player1).balance;

        vm.prank(player2);
        game.claimThrone{value: 1 ether}();

        uint256 player1BalanceAfterNextClaim = address(player2).balance;
        assertEq(player1BalanceBeforeNextClaim, player1BalanceAfterNextClaim);
    }
```

## Recommended Mitigation

To prevent this behaviour of the protocol, We can apply following measures to ensure previous king gets payout when next claim is claimed.

* Add a percantage for previous king payout from the next `claimFee` .
* Additionally adding a MINIMUM and MAXIMUM (in percantage) value a king can get as a payout from the protocol after the next claim.
* Defensive checks to make sure payout does not exceed more than Max and Min values of Payout.

Simple Example of how this could work is.

```diff
- uint256 previousKingPayout = 0;
// making sure that previousKingPayoutPercantage should not be  greater than for eg; 30% or it would take every fund not leaving anything for the pot
+ uint256 previousKingPayout = (sentAmount * previousKingPayoutPercentage) / 100;


// ETH transfer to previous king
+ if (previousKing != address(0) && previousKing != msg.sender) {
+    (bool success, ) = previousKing.call{value: previousKingPayout}("");
+    require(success, "Previous king payout failed");
+ }
```





