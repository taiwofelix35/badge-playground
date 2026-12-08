---
title: State variable shadowing
---
# State variable shadowing

A variable declared in a child contract with the same name as one in a parent silently shadows it;
writes go to a different slot than reads elsewhere expect.

```solidity
contract Child is Parent { uint256 public totalSupply; /* Parent also has totalSupply */ }
```
**Prevent:** compile with `shadowing` warnings treated as errors (`--deny-warnings` in CI) and keep
unique names.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
