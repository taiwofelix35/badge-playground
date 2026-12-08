---
title: Front-running and missing slippage
---
# Front-running and missing slippage

Mempool-visible calls without a minimum-output bound can be sandwiched.

```solidity
router.swapExactTokensForTokens(amountIn, 0, path, msg.sender, block.timestamp); // minOut = 0
```
**Prevent:** user-supplied `minOut`/deadline, private RPCs where appropriate, and commit-reveal for
sensitive parameters.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
