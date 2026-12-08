---
title: Oracle manipulation and stale prices
---
# Oracle manipulation and stale prices

Using a DEX pool's spot price or a single stale feed lets an attacker move the price within one
transaction (flash loans make this cheap).

```solidity
uint256 price = pool.slot0.sqrtPriceX96; // manipulable via a large swap
```
**Prevent:** TWAP with meaningful window, or a robust feed with `updatedAt` staleness checks and
deviation bounds; never trust an on-chain spot balance as a price.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
