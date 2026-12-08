---
title: Signature replay
---
# Signature replay

A signature valid in one context is often valid in another unless the digest binds everything.

```solidity
bytes32 digest = keccak256(abi.encodePacked(amount)); // no owner, nonce, chainId or contract address
```
**Prevent:** EIP-712 domain (name, version, chainId, verifyingContract), a nonce per signer, and a
deadline; track used nonces to prevent replay on the same chain.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
