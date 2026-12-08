---
title: Proxy storage collisions and uninitialized implementations
---
# Proxy storage collisions and uninitialized implementations

Upgradable proxies share storage layout with the implementation; adding a variable in the middle of
the layout, or leaving `initialize` unguarded, corrupts or hijacks the contract.

**Prevent:** append-only storage with gaps, run storage-layout checks in CI, and ensure the
implementation's `initialize` can only be called by the proxy (`_disableInitializers` in the constructor).

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
