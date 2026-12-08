---
title: Non-standard ERC-20 tokens
---
# Non-standard ERC-20 tokens

Fee-on-transfer, rebasing and non-returning tokens (and USDT's zero-first-approve quirk) break naive
`transfer`/`approve` assumptions.

```solidity
IERC20(token).transfer(recipient, amount);          // no return value check; USDT returns nothing
token.approve(spender, newAmount);                   // USDT reverts unless the old allowance was 0
```
**Prevent:** use SafeERC20 (or SafeTransferLib), measure `balanceOf` deltas, and reset allowances to 0 first.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
