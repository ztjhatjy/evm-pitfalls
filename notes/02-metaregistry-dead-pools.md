# 2. Curve MetaRegistry hands you dead pools

**The trap:** you want to swap token A ↔ token B on Curve, so you ask the canonical registry:

```
MetaRegistry.find_pool_for_coins(A, B)   # 0xF98B45FA17DE75FB1aD0e7aFD971b0ca00e379fC
                                          # selector 0xa87df06c
```

It returns *a* pool. You register it, quote it, and later discover the quote is nonsense — because
the pool it handed you is a **zero-balance husk** or a **metapool whose second coin is an LP token**,
not the direct pair you asked for.

## Real examples

Building offload routes for a liquidation engine, `find_pool_for_coins` misfired on **five
different stablecoins in one afternoon**:

| Query | What MetaRegistry returned | Reality |
|---|---|---|
| eUSD / USDC | eUSD/FRAXBP metapool | second coin is `crvFRAX` LP, not USDC — no direct exit |
| USD0 / USDC | a pool with `balances = [0, 0]` | dead husk |
| USDtb / USDC | another zero-balance pool | dead husk |
| PYUSD / USDC | a PYUSD/crvFRAX pool holding ~$217 | the real $41M pool was a *different* entry |
| GHO / crvUSD | wrong pool entirely | the venue actually carrying volume was elsewhere |

In every case the pool that *actually* carried the volume was found by asking an aggregator
(KyberSwap's route API names the pools its solver picks) and then verifying that pool on-chain.

## The defense

Never trust a registry answer structurally — **verify liquidity before you register**:

1. Read `coins(0)` / `coins(1)` and confirm they're the exact pair (not an LP token).
2. Read the pool's token balances (`balances(i)` or ERC-20 `balanceOf(pool)`); reject
   near-zero reserves.
3. Quote `get_dy` in both directions at a realistic size and sanity-check the rate against an
   independent anchor (an aggregator's rate, a Chainlink feed, the issuer's mint rate).
4. Cross-check *which* venue an aggregator actually routes through — that's your ground truth for
   "where the liquidity really is".

MetaRegistry is a discovery hint, not an oracle of truth. Treat its output as a candidate to be
falsified, not a fact.
