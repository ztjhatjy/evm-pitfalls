# evm-pitfalls

Field notes on on-chain data-plane pitfalls — the failure modes that don't show up in tutorials
and cost you a day each in production. Every entry is something I actually hit while building a
multi-protocol Ethereum liquidation engine, and every claim carries a verifiable anchor: a
contract address, a selector, or a reproduction.

Not a framework, not a listicle. Just the traps, why they happen, and how to defend against them.

## Contents

| # | Pitfall | One-liner |
|---|---------|-----------|
| 1 | [Revert is not a transport error](notes/01-revert-vs-transport.md) | Conflating them hides bugs or verifies ghosts |
| 2 | [Curve MetaRegistry returns dead pools](notes/02-metaregistry-dead-pools.md) | `find_pool_for_coins` will hand you zero-balance metapools |
| 3 | [EIP-1167 minimal proxies hide the real bytecode](notes/03-eip1167-proxy-bytecode.md) | Grepping the proxy for a selector always misses |
| 4 | [eth_getLogs block-range caps differ per provider](notes/04-getlogs-range-caps.md) | Some free tiers cap at 10 blocks; a null result is not "no events" |
| 5 | [Token decimals are not always what the docs say](notes/05-token-decimals-onchain.md) | Read decimals() on-chain; assuming 18 or 6 corrupts every USD figure |

## Why anchor everything?

Because on-chain "facts" rot. Registry answers change, pools drain, a market's oracle starts
reverting intermittently. A note that says "trust me" is worthless six months later; a note
with an address and a block number can be re-checked. Where a claim depends on live state, I say
so and give the query to reproduce it.

## License

Content: CC BY 4.0. Code snippets: MIT.
