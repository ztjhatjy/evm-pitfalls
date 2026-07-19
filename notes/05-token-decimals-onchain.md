# 5. Token decimals are not always what you assume

**The trap:** you hardcode `18` (or copy `6` from a doc) for a token's decimals, then compute USD
values. Every figure for that token is now off by orders of magnitude — and the bug is invisible
until a number looks absurd.

## Why it bites

Decimals are per-token and genuinely varied: USDC/USDT are 6, WBTC is 8, most ERC-20s are 18, and
newer stablecoins are inconsistent. A concrete surprise from production:

- **USDtb** (`0xC139190F447e929f090Edeb554D95AbB8b18aC1C`) is **18 decimals**, not the 6 you'd
  reflexively assume for a dollar stablecoin. Assume 6 and every USDtb balance is understated by
  10¹² — a $10M position reads as $0.00001.

And decimals interact with *denomination*:

- **EURC** (`0x1aBaEA1f7C830bD89Acc67eC4af516284b1bC33c`) quotes at ≈ **1.14**, not 1.0 — because
  it's euro-denominated. A "stablecoin ≈ $1" assumption misprices it by the EUR/USD rate, which
  looks like a 14% error that isn't one.

## The defense

Read `decimals()` on-chain, once, and cache it — never assume:

```python
DECIMALS = "0x313ce567"   # decimals()
raw = rpc.eth_call(token, DECIMALS)
decimals = int(raw, 16)
```

For USD values, price the token from an actual feed/quote — don't assume a stablecoin equals its
peg. A euro or gold-denominated "stable" is stable *in its own unit*, not in USD.

## The tell

When a USD figure is off by a clean power of ten (×10⁶, ×10¹²), suspect decimals before you
suspect the market. When it's off by a stubborn few percent that won't go away, suspect
denomination (EUR, GBP, XAU) or a structural discount, not a bug in your math.

> Measure the measurement first: when a number looks wrong, audit the pipeline — the token's
> decimals, its price source, the ABI decode — before you conclude anything about the chain.
