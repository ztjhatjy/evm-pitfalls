# 4. eth_getLogs block-range caps differ wildly per provider

**The trap:** you write an event backfill that scans `fromBlock`/`toBlock` in comfortable chunks
of a few thousand blocks. It works against your archive node. You point it at a free-tier endpoint
and it silently returns nothing, or 400s, or — worst — returns a partial set that *looks* complete.

## The reality

`eth_getLogs` range limits are not standardized. Measured on Ethereum mainnet:

| Provider (free tier) | Max block range per `eth_getLogs` |
|---|---|
| Alchemy | **10 blocks** (returns HTTP 400 stating the cap) |
| 1rpc | ~50 blocks |
| publicnode | rejects `getLogs` outright (HTTP 403) |
| dRPC | ~2000 blocks OK |
| Tenderly (free) | ~2000 blocks OK |
| your own archive / paid PAYG | effectively unlimited |

A backfill that needs to scan hours or days of blocks is dead on the 10-block tiers; a
head-following poller that scans ~1 block per tick is fine on almost anything.

## Two defenses

**1. Chunk to the *strictest* endpoint you might fail over to**, not the most generous. Make the
window a config value and default it low.

```python
GETLOGS_WINDOW = 2000     # tune down if any failover endpoint is stricter
for start in range(lo, hi + 1, GETLOGS_WINDOW):
    end = min(start + GETLOGS_WINDOW - 1, hi)
    logs += rpc.get_logs({"fromBlock": hex(start), "toBlock": hex(end), "topics": [...]})
```

**2. Never treat a non-array result as "no events".** A `null` / non-list response is a transport
anomaly, not an empty log set. Silently coercing it to `[]` loses events:

```python
res = rpc.call("eth_getLogs", [params])
if not isinstance(res, list):
    raise RpcError(f"getLogs returned non-array: {type(res)}")   # do NOT return []
```

## The tell

If a backfill's results depend on *which* endpoint happened to serve it, you have an unchunked or
silently-truncated scan. Pin the block range explicitly and assert the endpoint honored it
(some providers clamp `toBlock` without telling you — compare the highest returned block against
what you asked for).
