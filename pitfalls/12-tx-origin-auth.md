---
title: tx.origin authentication
---
# tx.origin authentication

`tx.origin` is the EOA that started the transaction; any contract it calls can impersonate it.

```solidity
require(tx.origin == owner); // a phishing contract can call this on the owner's behalf
```
**Prevent:** authenticate with `msg.sender` only.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
