# Smart-contract pitfalls — a quick checklist

Code-first notes on the bugs that show up most often in Solidity audits: **the bug, a minimal example, how to prevent it**, and a checklist to copy into your review notes.

Built for auditors and protocol engineers who want a fast refresher before a review, or a sanity list while writing a contract.

## The list

| # | Pitfall | Note |
|---|---|---|
| 01 | Reentrancy | [pitfalls/01-reentrancy.md](pitfalls/01-reentrancy.md) |
| 02 | Missing access control | [pitfalls/02-access-control.md](pitfalls/02-access-control.md) |
| 03 | Arithmetic and rounding | [pitfalls/03-arithmetic-rounding.md](pitfalls/03-arithmetic-rounding.md) |
| 04 | Oracle manipulation and stale prices | [pitfalls/04-oracle-manipulation.md](pitfalls/04-oracle-manipulation.md) |
| 05 | Front-running and missing slippage | [pitfalls/05-frontrunning-slippage.md](pitfalls/05-frontrunning-slippage.md) |
| 06 | Insecure randomness | [pitfalls/06-insecure-randomness.md](pitfalls/06-insecure-randomness.md) |
| 07 | ERC-4626 first-deposit inflation | [pitfalls/07-erc4626-donation.md](pitfalls/07-erc4626-donation.md) |
| 08 | Signature replay | [pitfalls/08-signature-replay.md](pitfalls/08-signature-replay.md) |
| 09 | Unbounded loops and gas griefing | [pitfalls/09-gas-griefing.md](pitfalls/09-gas-griefing.md) |
| 10 | Non-standard ERC-20 tokens | [pitfalls/10-non-standard-erc20.md](pitfalls/10-non-standard-erc20.md) |
| 11 | Proxy storage collisions and uninitialized implementations | [pitfalls/11-proxy-storage-collisions.md](pitfalls/11-proxy-storage-collisions.md) |
| 12 | `tx.origin` authentication | [pitfalls/12-tx-origin-auth.md](pitfalls/12-tx-origin-auth.md) |
| 13 | State variable shadowing | [pitfalls/13-storage-shadowing.md](pitfalls/13-storage-shadowing.md) |
| 14 | Approval front-running and infinite allowances | [pitfalls/14-allowance-front-running.md](pitfalls/14-allowance-front-running.md) |

## How to use it

- **Before an audit or review:** skim the table and check every row against the codebase. Most serious findings are one of these.
- **While coding:** when you touch an external call, an oracle, a transfer loop or a signature, open the matching note.
- **In a team:** use the checklist at the end of each note as a PR review template.

## Contributing

Found a mistake, or a pitfall that deserves a place here? Open a pull request that adds a file under `pitfalls/` in the same format — bug → minimal example → prevention → checklist — and add a row to the table above. Keep examples tiny and correct.

## Disclaimer

Educational material, not security advice. Patterns and tooling evolve; always verify against the latest Solidity documentation and OpenZeppelin Contracts, and get a professional audit before handling real funds.

## License

MIT — see [LICENSE](LICENSE).
