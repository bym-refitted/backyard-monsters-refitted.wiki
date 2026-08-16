# MR2 Bulk Map Endpoints

Two read-only endpoints that return an entire Map Room 2 world in a single request, replacing the 6,400 `getarea` calls currently needed to see one.

They exist because `getarea` mixes four kinds of data with wildly different lifetimes — deterministic terrain, slow-changing occupancy, per-tick resources, and per-viewer state. Because the per-viewer fields are in there, **no `getarea` response can ever be shared between two callers**, which is why it can never be cached. These endpoints emit only the first two kinds, so one computation serves every consumer.

| Endpoint | Returns | Changes |
|---|---|---|
| `GET /worldmapv2/terrain` | 800 × 800 height map | never |
| `GET /worldmapv2/snapshot` | every occupied cell + owners | on takeover / build / attack |

Live resources and monsters are deliberately **not** included — see [What is not included](#what-is-not-included).

---

## Contents

- [Authentication](#authentication)
- [GET /worldmapv2/terrain](#get-worldmapv2terrain)
- [GET /worldmapv2/snapshot](#get-worldmapv2snapshot)
- [Data you can derive without calling us](#data-you-can-derive-without-calling-us)
- [What is not included](#what-is-not-included)
- [Before and after](#before-and-after)

---

<br>

## Authentication

Both endpoints require a bearer token, the same one `player/getinfo` returns:

```
Authorization: Bearer <token>
```

They do **not** require Discord age verification (`verifyAccountStatus`), unlike `getarea`. The responses contain no per-viewer data, so any authenticated account can read them.

Rate limits are **per user**, not per IP, so a proxy serving many players is not penalised for sharing an egress address.

---

<br>

## `GET /worldmapv2/terrain`

The complete terrain height map for a world. Deterministic and fixed for the life of the world.

### Request

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `worldid` | query | uuid | yes | An existing **MR2** world |

| Header | Description |
|---|---|
| `Authorization` | `Bearer <token>` — required |
| `Accept-Encoding` | `br` preferred, then `gzip`, else identity |
| `If-None-Match` | Send a previously received `ETag` to get a `304` |

### Response

`200 application/octet-stream` — **640,000 raw bytes**, one unsigned byte per cell.

```
index = x * 800 + y        // 0 <= x,y < 800
value = terrain height     // integer, observed range 34-201
```

| Encoding | Size |
|---|---|
| brotli | **340 KB** |
| gzip | 467 KB |
| identity | 625 KB |

### Response headers

| Header | Value |
|---|---|
| `Cache-Control` | `public, max-age=31536000, immutable` |
| `ETag` | `"terrain-<paramsHash>-<worldid>"` |
| `Vary` | `Accept-Encoding` |
| `Content-Encoding` | `br` \| `gzip` \| *(absent)* |

**Cache this forever.** The ETag covers the terrain generation parameters as well as the world id, so it changes automatically if the map is ever regenerated differently.

### Status codes

| Code | Meaning |
|---|---|
| `200` | The map |
| `304` | Your cached copy is current |
| `400` | `worldid` missing, unknown, or not an MR2 world |
| `401` | Missing or invalid token |
| `429` | Rate limited — 10 requests per minute |

### Example

```bash
curl --compressed \
  -H "Authorization: Bearer $TOKEN" \
  "https://server.bymrefitted.com/worldmapv2/terrain?worldid=$WORLD" \
  -o terrain.bin
```

```python
import requests

r = requests.get(
    f"{BASE}/worldmapv2/terrain",
    params={"worldid": world_id},
    headers={"Authorization": f"Bearer {token}"},
)
heights = r.content                      # bytes, len == 640_000
height_at = lambda x, y: heights[x * 800 + y]
```

> `requests` sends `Accept-Encoding: gzip, deflate` by default, so you will get the 467 KB gzip copy.
> `pip install brotli` drops that to 340 KB automatically.

---

<br>

## `GET /worldmapv2/snapshot`

Every cell in a world that holds state you cannot derive: player main yards, their outposts, and wild monster camps that have been attacked.

### Request

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `worldid` | query | uuid | yes | An existing **MR2** world |

Same headers as `/terrain`.

### Response

`200 application/json`

```jsonc
{
  "worldid": "1fea8784-01c7-473d-9a2c-3703b673abb8",
  "generatedAt": 1755235200,          // unix seconds this snapshot was built
  "players": {
    "3630": { "name": "NarumiVT", "avatar": "https://cdn.discordapp.com/avatars/..." }
  },
  "cells": [
    [243, 405, 3, 3630, "19067871243405", 3246606, 2, 0, 0, 0, 0]
  ]
}
```

#### `cells` — positional arrays

Key names are omitted because there are six figures of rows. The order is **stable**: fields may be appended in future, never reordered.

| # | Field | Type | Description |
|---|---|---|---|
| 0 | `x` | int | Cell X, 0–799 |
| 1 | `y` | int | Cell Y, 0–799 |
| 2 | `base_type` | int | `1` attacked wild camp · `2` main yard · `3` outpost |
| 3 | `uid` | int | Owner user id — **`0` for wild camps** |
| 4 | `baseid` | string | Base identifier |
| 5 | `empirevalue` | int | Empire value |
| 6 | `flinger` | int | Flinger level |
| 7 | `catapult` | int | Catapult level |
| 8 | `damage` | int | Damage percentage, 0–100 |
| 9 | `protected` | int | Protection expiry, unix seconds (`0` = none) |
| 10 | `destroyed` | int | `1` if destroyed |

#### `players` — owner sidecar

Keyed by `uid`. Owners appear **once**, not once per cell they hold — on a populated world that is ~118 repeats saved per player.

| Field | Type | Description |
|---|---|---|
| `name` | string | Username |
| `avatar` | string \| null | Avatar URL |

> **Wild camps (`base_type: 1`) have `uid: 0` and no `players` entry.** Look it up defensively.
> Their `empirevalue`, `flinger`, `catapult` and `protected` are always `0` — only `damage` and `destroyed` carry meaning.

### Response headers

| Header | Value |
|---|---|
| `Cache-Control` | `public, max-age=60` |
| `ETag` | `"snapshot-<payloadHash>"` |
| `Vary` | `Accept-Encoding` |

Rebuilt at most **once a minute per world**. Polling more often than that is harmless but returns the same `ETag` — send it as `If-None-Match` and you will get a `304` with an empty body.

### Status codes

Same as `/terrain`. Rate limit is **10 requests per minute**.

### Size

Measured on the largest world (JediMuffin, 136,646 cells, 1,157 owners):

| Encoding | Size |
|---|---|
| identity | 7.12 MB |
| gzip | 1.64 MB |
| **brotli** | **1.31 MB** |

---

<br>

## Data you can derive without calling us

Wild monster camps that have **not** been attacked have no database row at all — they are computed from coordinates. You can reproduce them locally rather than fetching them:

```python
TRIBES = ["Legionnaire", "Kozu", "Abunakki", "Dreadnaut"]
MIN_LEVEL = {"Legionnaire": 25, "Kozu": 29, "Abunakki": 25, "Dreadnaut": 25}

def tribe_at(x, y):
    return TRIBES[(x + y) % len(TRIBES)]

def level_at(x, y):
    tribe = tribe_at(x, y)
    low = MIN_LEVEL[tribe]
    return ((x + y) % (45 - low)) + low
```

`baseid` is likewise deterministic — FNV-1a over the world uuid, constrained to 8 digits, then zero-padded coordinates:

```python
def base_id(world_uuid, x, y):
    h = 0x811C9DC5
    for ch in world_uuid:
        h = ((h ^ ord(ch)) * 0x01000193) & 0xFFFFFFFF
    world_hash = ((h & 0xFFFFFF) % 90_000_000) + 10_000_000
    return f"{world_hash}{x:03d}{y:03d}"
```

So a full world view needs **terrain (once) + snapshot (per poll)** and nothing else.

> All three formulas above were verified against the server implementation across 8,928 coordinates on 3 worlds — 0 mismatches.
>
> **If you port `base_id` to a language with fixed-width integers**, note the hash relies on 32-bit wrapping multiplication. Python's arbitrary-precision ints with the `& 0xFFFFFFFF` mask handle this correctly as written; in JavaScript you must use `Math.imul(h, 0x01000193)`, because a plain `*` loses precision and produces wrong ids.

---

<br>

## What is not included

| Field | Why |
|---|---|
| `r` — resources | Changes every tick. Including it would make the snapshot uncacheable and give every caller a different response. It is also the most abuse-adjacent field in the set — a live map of who is worth raiding. |
| `m` — monsters | Averages **223 bytes per cell** (~30 MB per world) and is discarded by known consumers on arrival. |
| `mine`, `t` — truce | Per-viewer by definition. |
| `lo` — locked, online | Derived from last-seen and live attack state; sub-minute volatility. |
| `i` — terrain height | Comes from `/terrain`. |

These stay on `getarea`, which remains available for targeted per-cell reads.

---

<br>

## Before and after

### For a consumer building a world view

| | `getarea` sweep | Bulk endpoints |
|---|---|---|
| Requests per world | **6,400** | **2** (then 1 per poll) |
| Wall time for a full scan | **~3.5 hours** at 30 req/min | **~1.2 seconds** |
| Repeat cost | another full sweep | `304`, empty body |
| Terrain refetch | every sweep | never — `immutable` for a year |
| Wasted overlap | 21% (zones return 11×11, not 10×10) | none |

### For the server

| | `getarea` sweep | Bulk endpoints |
|---|---|---|
| Postgres queries | **~38,000** per sweep | **2 per world per minute**, shared by all consumers |
| Cacheable | no — per-viewer fields | yes |
| Cost of N consumers | N × everything | same as one |

### Payload

Per owned cell, `getarea` ships data the bulk endpoints omit or deduplicate:

```
monsters blob : 223 bytes   -> excluded entirely (~30 MB/world)
avatar URL    :  92 bytes   -> sent once per player, not once per cell
```

A full world via `getarea` transfers tens of megabytes. Via the bulk endpoints it is **340 KB once, then 1.37 MB per poll**.