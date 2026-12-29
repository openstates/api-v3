# Bulk Postgres dump downloads: require an API key and limit re-downloads

Status: **proposal** (December 2026)

## Summary

Postgres dump downloads (`https://data.openstates.org/postgres/...`) move behind the existing Open States API key system:

1. Users request a dump from a new API v3 endpoint, `GET /bulk/postgres/{path}`, using their usual API key.
2. The API checks the key, checks the user's tier and their dump download limits (in Redis), and responds with a
   **302 redirect to a short-lived CloudFront signed URL**.
3. CloudFront stops serving `/postgres/*` without a valid signature.

The dump bytes are still served from CloudFront's cache. The API only issues links; it never proxies the ~11 GB files.

```
curl -L -o dump.pgdump "https://v3.openstates.org/bulk/postgres/monthly/2026-12-public.pgdump?apikey=YOUR_KEY"

  → API v3 checks key, tier and download limits, then returns 302 to:
  → https://data.openstates.org/postgres/monthly/2026-12-public.pgdump?k=<keyholder tag>&Expires=…&Signature=…&Key-Pair-Id=…
```

## Why

An analysis of the CloudFront access logs for the `data.openstates.org` distribution, comparing November and December 2026:

- **Bandwidth rose from ~213 GB/day in November to ~342 GB/day in December (+60%).**
- **The Postgres dumps are ~80% of all bytes.** The monthly dump is 10.85 GB. Each daily dump is also a full copy
  (~10.9 GB), not an incremental one.
- **The monthly dump's audience doubled:** about 2,900 IPs fetched it in December vs 1,800 in November.
- **Repeated downloading is a big share of the traffic:**
  - One crawler rotated across 228 IPs at AWS, Azure and a residential ISP and pulled ~79 copies of the December
    monthly dump (~860 GB).
  - Another single IP pulled 17 copies in 4 days.
  - On one day, a shared cloud egress range pulled ~31 copies (333 GB) from ~100 IPs.
- **Partial ("range") requests are normal:** 75% of monthly-dump requests are range requests (resumes and parallel
  downloaders), and dump URLs got ~13.7k HEAD requests in December from clients checking whether files had changed.
- **Daily dumps have a small audience but high volume:** 146 IPs, 1.6 TB in December.

Blocking IPs one at a time doesn't keep up with crawlers that rotate IPs, and limiting per IP would have saved only
~0.9 of December's 7.6 TB of dump traffic. Tying downloads to an API key does three things:

- Groups a crawler's many IPs under one keyholder.
- Stops anonymous traffic from crawlers and automated agents.
- Makes every download traceable to an account.

## Design

### Request flow

| Step | Component | Behavior |
|---|---|---|
| 1 | Client | `GET /bulk/postgres/{path}` on API v3 with `?apikey=` or `X-API-KEY` |
| 2 | API v3 | Validates the key with the existing `apikey_auth` (this also counts as one normal API call) |
| 3 | API v3 | Checks the user's tier is allowed this dump type (daily dumps need **bronze** or higher) |
| 4 | API v3 | Checks and increments the download counters in Redis |
| 5 | API v3 | Returns a `302` to a CloudFront signed URL that expires in 6 hours |
| 6 | CloudFront | Checks the signature and serves the file from cache, including range requests |

### Access and limits by tier

| Tier | Monthly dumps | Daily dumps | Link requests per file per 30 days | Dump link requests per calendar month |
|---|---|---|---|---|
| default | yes | **no** (403, upgrade required) | 3 | 10 |
| bronze | yes | yes | 3 | 40 |
| silver | yes | yes | 5 | 100 |
| unlimited | yes | yes | 1000 | 10000 |

Notes:

- **What counts:** a "link request" is a GET that yields a new signed URL. If the same key requests the same file again
  while its last link is still valid (6 hours), it isn't counted. That keeps resumes, retries and parallel range
  downloads free.
- **Room for daily users:** bronze's 40 a month covers daily dumps every day (~31) plus the monthly dump with a few
  retries.
- **Tunable:** these numbers are a starting point and can be adjusted.
- **Schema files are unrestricted:** `/postgres/schema/*` stays public (the files are tiny).

### Keyholder tag for logging

Before signing, the API adds `k=<first 12 hex characters of sha256(profile id)>` to the URL. CloudFront access logs
include the query string, so **bandwidth can then be attributed to individual keyholders** instead of IPs, without
exposing API keys in logs.

### What we decided not to do

- **No binding of signed URLs to the requester's IP.** The API key already identifies the user, and IP binding breaks
  for users whose API request and download leave from different addresses (IPv4/IPv6, corporate proxies).
- **No HEAD support on the download endpoint.** A HEAD response would carry the signed URL in its `Location` header,
  which is a free, uncounted link. Clients that check for new files should use the list endpoint below.

### List endpoint

`GET /bulk/postgres` (API key required, counts as one normal API call, no download limit) returns the available dumps:
path, size, last-modified date and checksum. Clients can check for a new dump without downloading anything. The
listing is built from S3 and cached for a few minutes.

## Implementation (API v3)

### Changes

1. **`api/auth.py`**: `apikey_auth` currently returns nothing. Make it `return key` (the `Profile`) so endpoints can
   read the tier and profile id. Existing endpoints ignore the return value, so they're unaffected.
2. **`api/bulk.py`**: new router containing the list and download endpoints (sketch below).
3. **`api/main.py`**: `app.include_router(bulk.router)`.
4. **`pyproject.toml`**: add `cryptography`, used for RSA-SHA1 CloudFront URL signing.
5. **Configuration** (secrets):
   - `CF_KEY_PAIR_ID`: the CloudFront public key ID.
   - `CF_PRIVATE_KEY`: the matching PEM private key.
   - `BULK_BASE_URL`: defaults to `https://data.openstates.org`.
   - `BULK_S3_BUCKET` / `BULK_S3_PREFIX`: where the list endpoint reads from.
6. **Tests**:
   - Signing: the policy and signature format, and a check that a URL we sign verifies against the public key.
   - Limits: per-file and per-month limits, the free-retry window, tier gating of daily dumps, and rejection of
     invalid paths.

### Sketch

```python
# api/bulk.py
import base64, datetime, hashlib, json, os, re, time
from dataclasses import dataclass
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding
from fastapi import APIRouter, Depends, HTTPException
from fastapi.responses import RedirectResponse
from .auth import apikey_auth, limiter

router = APIRouter()
BULK_BASE = os.environ.get("BULK_BASE_URL", "https://data.openstates.org")
KEY_PAIR_ID = os.environ["CF_KEY_PAIR_ID"]
PRIVATE_KEY = serialization.load_pem_private_key(os.environ["CF_PRIVATE_KEY"].encode(), None)
LINK_TTL = 6 * 3600  # long enough for ~11 GB on a slow connection, plus resumes

MONTHLY_RE = re.compile(r"^monthly/\d{4}-\d{2}-public\.pgdump$")
DAILY_RE = re.compile(r"^daily/\d{4}-\d{2}-\d{2}-public\.pgdump$")


@dataclass
class DumpLimit:
    daily_allowed: bool
    per_file: int   # link requests per file per 30 days
    per_month: int  # link requests per calendar month (all dumps)


LIMITS = {
    "default": DumpLimit(False, 3, 10),
    "bronze": DumpLimit(True, 3, 40),
    "silver": DumpLimit(True, 5, 100),
    "unlimited": DumpLimit(True, 1000, 10000),
}


def _cf_b64(data: bytes) -> str:
    return base64.b64encode(data).decode().translate(str.maketrans("+=/", "-_~"))


def sign_url(url: str, expires: int) -> str:
    """CloudFront canned-policy signed URL. `url` must already contain a query string."""
    policy = json.dumps(
        {"Statement": [{"Resource": url, "Condition": {"DateLessThan": {"AWS:EpochTime": expires}}}]},
        separators=(",", ":"),
    )
    signature = PRIVATE_KEY.sign(policy.encode(), padding.PKCS1v15(), hashes.SHA1())
    return f"{url}&Expires={expires}&Signature={_cf_b64(signature)}&Key-Pair-Id={KEY_PAIR_ID}"


@router.get("/bulk/postgres/{path:path}", tags=["bulk"])
def postgres_dump(path: str, profile=Depends(apikey_auth)):
    limit = LIMITS.get(profile.api_tier, LIMITS["default"])
    if DAILY_RE.match(path):
        if not limit.daily_allowed:
            raise HTTPException(403, "Daily dumps require a bronze or higher API tier. "
                                     "Monthly dumps are available at your current tier.")
    elif not MONTHLY_RE.match(path):
        raise HTTPException(404, "Unknown dump; see /bulk/postgres for available files.")

    r, key = limiter.redis, profile.api_key
    # A repeat request while the previous link is still valid (resume/retry) is free.
    if r.set(f"dl:{key}:{path}:recent", 1, nx=True, ex=LINK_TTL):
        file_key = f"dl:{key}:{path}"
        month_key = f"dl:{key}:{datetime.date.today():%Y%m}"
        pipe = r.pipeline()
        pipe.set(file_key, 0, nx=True, ex=30 * 86400).incr(file_key)
        pipe.set(month_key, 0, nx=True, ex=32 * 86400).incr(month_key)
        _, n_file, _, n_month = pipe.execute()
        if n_file > limit.per_file or n_month > limit.per_month:
            r.delete(f"dl:{key}:{path}:recent")
            raise HTTPException(
                429,
                f"Download limit reached: {limit.per_file} per file per 30 days, "
                f"{limit.per_month} per month. Contact us if you need higher limits.",
            )

    tag = hashlib.sha256(profile.id.encode()).hexdigest()[:12]
    signed = sign_url(f"{BULK_BASE}/postgres/{path}?k={tag}", int(time.time()) + LINK_TTL)
    return RedirectResponse(signed, status_code=302)
```

(The `GET /bulk/postgres` list endpoint isn't shown.)

## Infrastructure (CloudFront)

1. **Create a CloudFront public key and key group.** Generate an RSA 2048 key pair, upload the public key, put it in a
   key group, and store the private key and public key ID in the API's secrets.
2. **Add cache behaviors to the `data.openstates.org` distribution, in this order:**
   - `/postgres/schema/*`: public (no change from today).
   - `/postgres/*`: **Restrict viewer access → Trusted key groups**, using the new key group.
3. **Keep query strings out of the cache key** on the `/postgres/*` behavior (e.g. the managed *CachingOptimized*
   policy). Otherwise every signature counts as a separate URL and caching stops working. Query strings are still
   written to the access logs, so the `k=` tag is preserved.
4. **No other changes:** the origin, `/csv/*`, `/json/*`, `/people/*` and other paths stay as they are. The CSV/JSON
   zips (~65 GB/day) could move to the same pattern in a later phase.

## Rollout

1. **Ship the API endpoints** (`/bulk/postgres`, `/bulk/postgres/{path}`) while the dumps are still public.
2. **Update the docs and the download links** on openstates.org and docs.openstates.org to the new endpoint, with
   `curl -L` in every example (curl doesn't follow redirects without `-L`; Python `requests`, `httpx` and Node
   `fetch` do by default).
3. **Announce it** to users (mailing list, site banner, GitHub discussions), with a date the public dump URLs will stop
   working, about 3–4 weeks out.
4. **Enable the trusted key group** on the `/postgres/*` behavior on that date. Anonymous requests get `403`.
5. **Monitor** for the first few weeks:
   - CloudFront logs for IPs still requesting the old URLs.
   - API 403/429 rates on `/bulk/postgres`.
   - Support requests asking for higher limits.
   - Bandwidth by `k=` tag, to check the limits are about right.

**Rollback:** remove the trusted key group from the `/postgres/*` behavior. Signed URLs keep working because CloudFront
ignores the extra query parameters, so no API change is needed.

## Open questions

- **Wording:** the text of the 403/429 messages, and where users request higher limits or a tier upgrade.
- **Existing bronze users:** whether anyone currently on the default tier who relies on daily dumps should be moved to
  bronze before cutover. The `k=` logging only starts after launch, so they would have to be found through the
  announcement.
- **Retention:** how long old daily dumps are kept, since each is a full ~11 GB copy.
