---
title: Reentrancy
---
# Reentrancy

An external call can call back into your contract before the first invocation finishes, so state read
after the call may still be the *old* state.

```solidity
function withdraw() external {
    uint256 amount = balanceOf[msg.sender];
    (bool ok, ) = msg.sender.call{value: amount}(""); // attacker re-enters here
    require(ok);
    balanceOf[msg.sender] = 0;                        // too late
}
```
**Prevent:** checks-effects-interactions, ReentrancyGuard, or a pull-payment pattern.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
