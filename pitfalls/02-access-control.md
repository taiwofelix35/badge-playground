---
title: Missing access control
---
# Missing access control

Functions that move funds or change parameters must check `msg.sender` explicitly; a missing `onlyOwner`
on one setter is enough.

```solidity
function setFeeReceiver(address who) external { feeReceiver = who; } // anyone can redirect fees
```
**Prevent:** role checks on every privileged function; test that a non-owner call reverts.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
