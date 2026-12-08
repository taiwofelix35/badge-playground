# Smart-contract pitfalls — a quick checklist

Short, code-first notes on the bugs I see most in audits. Each file: the bug, a minimal example, how to prevent it.

- [Reentrancy](pitfalls/01-reentrancy.md)
- [Missing access control](pitfalls/02-access-control.md)
- [Arithmetic and rounding](pitfalls/03-arithmetic-rounding.md)
- [Oracle manipulation and stale prices](pitfalls/04-oracle-manipulation.md)
- [Front-running and missing slippage](pitfalls/05-frontrunning-slippage.md)
- [Insecure randomness](pitfalls/06-insecure-randomness.md)
- [ERC-4626 first-deposit inflation](pitfalls/07-erc4626-donation.md)
- [Signature replay](pitfalls/08-signature-replay.md)
- [Unbounded loops and gas griefing](pitfalls/09-gas-griefing.md)
- [Non-standard ERC-20 tokens](pitfalls/10-non-standard-erc20.md)
- [Proxy storage collisions and uninitialized implementations](pitfalls/11-proxy-storage-collisions.md)
- [tx.origin authentication](pitfalls/12-tx-origin-auth.md)
- [State variable shadowing](pitfalls/13-storage-shadowing.md)
- [Approval front-running and infinite allowances](pitfalls/14-allowance-front-running.md)
