---
title: Approval front-running and infinite allowances
---
# Approval front-running and infinite allowances

Changing a non-zero allowance to another non-zero value can be front-run: the attacker spends the old
allowance before the new one lands, then spends the new one too.

**Prevent:** set allowance to 0 first (two transactions), use `permit` (EIP-2612), or use
`increaseAllowance`/`decreaseAllowance`; avoid infinite allowances in user-facing code.

## Checklist
- [ ] Review the relevant code path for this issue
- [ ] Add a test that fails before the fix
