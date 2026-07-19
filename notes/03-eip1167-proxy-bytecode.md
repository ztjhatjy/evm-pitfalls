# 3. EIP-1167 minimal proxies hide the real bytecode

**The trap:** you want to know whether a contract implements some function — say, to classify a
Curve pool as StableSwap-NG by probing for the `exchange_received` selector `0xddc1f59d`. So you
fetch its bytecode and grep for the selector:

```python
code = eth_getCode(pool)
is_ng = "ddc1f59d" in code        # WRONG for a proxy
```

For a proxy this always says "no", even when the implementation clearly has it.

## Why

Many factory-deployed pools are [EIP-1167 minimal proxies](https://eips.ethereum.org/EIPS/eip-1167):
a ~45-byte stub whose only job is to `DELEGATECALL` a fixed implementation. The selector you're
looking for lives in the **implementation**, not the stub. The stub bytecode looks like:

```
363d3d373d3d3d363d73<20-byte-impl-address>5af43d82803e903d91602b57fd5bf3
```

Grep the stub and you'll never find application selectors — there are none there.

## The defense

Detect the proxy, extract the implementation address from the fixed offset, then inspect *that*:

```python
def resolve_impl(code_hex: str) -> str | None:
    b = bytes.fromhex(code_hex.removeprefix("0x"))
    # EIP-1167 stub is 45 bytes; impl address sits at bytes 10..30
    if len(b) == 45 and b.startswith(bytes.fromhex("363d3d373d3d3d363d73")):
        return "0x" + b[10:30].hex()
    return None                       # not a minimal proxy

impl = resolve_impl(code) or pool     # fall back to the pool itself
target_code = eth_getCode(impl)
is_ng = "ddc1f59d" in target_code[2:]
```

Verified example: the msETH/WETH Curve pool `0xa4c567c662349bec3d0fb94c4e7f85ba95e208e4` is a
45-byte 1167 stub → implementation `0xc629a01ec23ab04e1050500a3717a2a5c0701497`, and only the
implementation's dispatch table contains `PUSH4 63ddc1f59d`.

## Bonus tell

Some non-1167 proxies (UUPS, Vyper `create_from_blueprint`, custom stubs) also delegate. If a
contract's code is suspiciously short (< ~100 bytes) and does nothing but delegate, assume the
logic is elsewhere and resolve it before drawing any conclusion from bytecode.
