---
title: Insecure randomness
---
# Insecure randomness

`block.timestamp`, `block.prevrandao` and `blockhash` are observable or influenceable by validators
and useless for value-bearing randomness.

```solidity
uint256 r = uint256(keccak256(abi.encodePacked(block.timestamp, msg.sender))) % 100; // predictable
```
**Prevent:** a commit-reveal scheme or a verifiable randomness beacon (e.g. Chainlink VRF) with a
subscription and a proper fulfilment check.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
