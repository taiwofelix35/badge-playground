---
title: Arithmetic and rounding
---
# Arithmetic and rounding

Solidity >=0.8 reverts on overflow, but rounding direction and `unchecked` blocks still bite. Round
*against* the protocol when minting shares and *for* the protocol when burning.

```solidity
uint256 shares = assets * totalShares / totalAssets;          // truncation favours the vault
uint256 assets  = shares * totalAssets / totalShares;          // truncation favours the vault again? check both
```
**Prevent:** multiply before dividing (or use `mulDiv`), document the rounding direction, test edge amounts (1 wei).

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
