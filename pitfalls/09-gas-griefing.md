---
title: Unbounded loops and gas griefing
---
# Unbounded loops and gas griefing

Iterating over an array a user can grow lets anyone push a function past the block gas limit.

```solidity
for (uint256 i = 0; i < holders.length; i++) distribute(holders[i]); // anyone can join `holders`
```
**Prevent:** bound the array, paginate, or push payouts to a claim pattern.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
