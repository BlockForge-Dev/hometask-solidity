# Upland / Valiant Solution LLC — Solidity Home Task

## Overview

This repository contains my submission for the Solidity technical assessment.

The task was to update the existing lottery contract so that the house edge is no longer fixed, but instead depends on the number of marked cells in a player's bet.

## Task Summary

The required house edge rules were:

- **1 marked cell** → **12%**
- **2–3 marked cells** → **10%**
- **4–6 marked cells** → **8%**

The implementation needed to ensure that this dynamic house edge is applied consistently in all relevant paths:
- house fee routing
- net bet amount calculation
- expired bet refund behavior

At the same time, the rest of the contract behavior was expected to remain unchanged.

## What I Changed

The main change was made in `contracts/EthexLoto.sol`.

### Implementation details

I introduced a single source of truth for dynamic house edge selection based on the number of marked cells.

This logic:
- rejects zero marked cells
- returns the correct percentage for each allowed marked-cell range
- is reused in the existing betting flow

I then applied that calculated house edge to:
1. **house fee calculation**
2. **net bet amount calculation**
3. **expired refund behavior**

Because expired refunds use the already-netted stored bet amount, the refund flow automatically reflects the same dynamic fee logic once the net bet amount is calculated correctly during bet placement.

## Design Approach

My goal was to keep the patch:
- **minimal**
- **clear**
- **consistent with the existing contract structure**

I intentionally avoided:
- changing public interfaces unnecessarily
- redesigning unrelated contract behavior
- modifying jackpot logic outside the required fee interaction
- introducing broad refactors

The solution is deliberately small and focused on the exact task requirements.

## Key Contract Behavior

### Dynamic house edge selection
The contract now derives house edge from the marked-cell count:

- 1 cell → 12%
- 2–3 cells → 10%
- 4–6 cells → 8%

### Fee routing
The computed house fee is transferred using the dynamically selected percentage.

### Net bet amount
The amount stored for the bet is reduced using:
- jackpot fee
- dynamic house fee

### Expired refunds
Expired refunds use the stored net bet amount, so refund behavior reflects the same dynamic house edge logic.

## Validation

I verified the implementation against the provided candidate test expectations.

The important behaviors confirmed were:
- correct house fee routing for marked-cell counts from 1 to 6
- revert behavior for zero marked cells
- expired refund behavior using the dynamic house edge





## Notes on Local Test Execution

The Solidity contract changes themselves are small and focused. During validation, I also encountered some local environment instability related to the older Truffle/Ganache test setup on Windows. To make test execution more repeatable, I used an explicit local Truffle configuration with a fixed Ganache port.

That tooling issue was separate from the contract patch itself.

## Files Changed

Primary contract change:
- `contracts/EthexLoto.sol`

Support / local environment files may also appear depending on dependency setup, but the core task implementation is centered in the contract above.

## How to Run

### Install dependencies
```bash
npm install