---
title: ERC-4626 first-deposit inflation
---
# ERC-4626 first-deposit inflation

An empty vault can be donated assets directly to inflate `totalAssets` before the first depositor,
making the next depositor's shares worthless (and rounding the attacker's own shares up).

**Prevent:** mint dead shares on deployment, enforce a minimum first deposit, or use virtual offsets
(OpenZeppelin's `ERC4626` inflation protection).

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
