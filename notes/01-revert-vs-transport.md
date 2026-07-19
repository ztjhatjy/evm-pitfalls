# 1. A revert is not a transport error

**The trap:** you wrap `eth_call` in a generic `try/except`, and treat every exception the same —
retry, or return "not found". Two completely different events now look identical:

- **Transport failure** — the RPC node timed out, rate-limited you, returned a 502. The truth is
  *unknown*; you should retry or fail over.
- **Execution revert** — the node ran your call and the contract reverted (`require` failed,
  oracle stale, position not liquidatable). This is a **real answer**. Retrying it on another
  endpoint just reverts again and wastes latency.

Conflate them and you get one of two silent bugs:

- Treat a revert as a transient error → you retry forever, or you hide a genuine "no".
- Treat a transport failure as a revert → you record a *ghost*: "position is healthy / market has
  no pool" when actually you never got an answer.

## Why it's easy to get wrong

JSON-RPC signals a revert through the `error` object, same channel as transport-level problems.
You have to inspect it:

```json
{ "error": { "code": 3, "message": "execution reverted", "data": "0x08c379a0..." } }
```

A revert typically has `code == 3`, or `"revert"` in the message, or a non-null `data` field
(the ABI-encoded revert reason). Rate limits are usually `-32005` or HTTP 429. Everything else
is transport-ish.

## The defense

Two exception types, and never retry the revert:

```python
class RpcError(Exception):   ...   # transport / node failure — retry / fail over
class RpcRevert(Exception):  ...   # the contract executed and said no — a real answer

# in the raw call handler:
err = resp.get("error")
if err:
    code, msg = err.get("code"), str(err.get("message", ""))
    if code in RATE_LIMIT_CODES:
        raise RpcError("rate limited")           # cool down + fail over
    if code == 3 or "revert" in msg.lower() or err.get("data") is not None:
        raise RpcRevert(msg, err.get("data"))    # propagate — do NOT retry elsewhere
    raise RpcError(f"rpc error {code} {msg}")
```

In the failover loop, `RpcRevert` propagates immediately; `RpcError` moves to the next endpoint.

A reference implementation is in
[evm-batchkit](https://github.com/ztjhatjy/evm-batchkit) (`rpc_pool.py`).

## The tell

If your indexer or liquidation bot ever reports a position as healthy/absent and you later find it
was real, check this first. Nine times out of ten a transport blip was silently recorded as a
definitive on-chain "no".
