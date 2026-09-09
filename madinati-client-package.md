# madinati-client

Python client for the **Madinati Integration Guide** (Ministry of
Municipalities and Housing / Balady), **Version 1.10.0**.

> **A note on "SOAP"**: the Madinati API documented in the guide is REST
> over JSON (OAuth2 client-credentials auth, then plain `POST`/`GET`/`PUT`
> with JSON bodies) — there's no WSDL or SOAP envelope anywhere in it, so
> there's nothing a SOAP library could point at. What this package gives
> you is the next best thing: **one client object, one documented method
> per service**, so it *feels* like a SOAP-style RPC client even though
> the wire protocol is REST. Built on `requests`.

## Install

```bash
pip install -e .          # from this folder
# or, for running the tests too:
pip install -e ".[test]"
```

Longer copy-paste workflows, error-code tables, and operational caveats live in **[docs/USAGE.md](docs/USAGE.md)**. Product flows and acceptance criteria live in **[docs/USER_STORIES.md](docs/USER_STORIES.md)**.

## Quickstart

```python
from madinati_client import MadinatiClient, MadinatiBusinessError

client = MadinatiClient(
    consumer_key="...",       # from the MOMRAH integration team
    consumer_secret="...",
    environment="staging",    # or "production"
)

try:
    result = client.verify_qualified(commercial_number=4030212992)
    print(result)  # {'responseCode': '1', 'responseMessage': 'Qulified'}
except MadinatiBusinessError as e:
    print(e.response_code, e.response_message)
```

Authentication is automatic and cached — every method calls
`authenticate()` internally and refreshes the token before it expires.
You only need to call `client.authenticate()` yourself if you want to
force a refresh.

## Method reference

Every method maps 1:1 to a section of the guide. Full parameter and
return-value documentation is in each method's docstring
(`help(client.create_contract)`, etc.) — this table is just an index.

| Method | Guide section | HTTP |
|---|---|---|
| `authenticate()` | 3.1 Authentication Service | `POST /oauth/v1/token` |
| `create_contract(...)` | 3.2 Create Contract Service | `POST /v1/madinati/create-contract` |
| `verify_qualified(...)` | 3.3 VerifyQualified | `GET /v1/madinati/verify-qualified` |
| `link_contract_license(...)` | 3.4 Link Contract License | `POST /v1/madinati/link-contract-license` |
| `get_contract_status(...)` | 3.5 Get Contract Status | `GET /v1/madinati/contract-status` |
| `update_contract(...)` | 3.6 Update Contract | `PUT /v1/madinati/contract` |
| `check_license_supply(...)` | 3.7 Check License Supply | `GET /v1/madinati/mrdm/check-license-supply` |
| `create_contract_construction(payload)` | 3.8 Create Contract Construction | `POST /v1/madinati/create/construction-contracts` |
| `update_contract_weight_construction(payload)` | 3.9 Update Contract Weight Construction | `PUT /v1/madinati/update/construction-weights` |
| `cancel_contract_construction(...)` | 3.10 Cancel Contract Construction | `POST /v1/madinati/contracts/cancellation-constructions` |
| `vehicles_tracking(records)` | 3.11 Vehicles Tracking | `POST /v1/madinati/vehicles-tracking` |
| `update_waste_contract(...)` | 3.12 Update Waste Contract | `PUT /v1/madinati/waste-contracts` |

Two methods (`create_contract_construction`, `update_contract_weight_construction`)
take a raw `dict` payload instead of ~20–30 keyword arguments, because
their request bodies are deeply nested per the guide (license status/type
objects, owner arrays, engineering office objects, etc.). Their docstrings
show a complete example dict copied from the guide's own sample requests.

## Error handling

All exceptions inherit from `MadinatiError`:

| Exception | Raised when |
|---|---|
| `MadinatiValidationError` | A client-side check (batch size, IMEI format, geo range, angle) fails **before** any network call — saves an API round-trip on input the server would reject anyway. Only active when `validate_inputs=True` (the default). |
| `MadinatiAuthError` | Bad consumer key/secret, or the API reports the access token expired/invalid (`statusDetails.code == 401`). |
| `MadinatiBusinessError` | The call succeeded at the transport level but Madinati returned a business error (`statusDetails.code == 400` with a `data.responseCode` other than `"1"`). Carries `.response_code`, `.response_message`, and `.raw_response`. |
| `MadinatiTransportError` | Network failure, timeout, or an HTTP-level error the guide doesn't treat as a business error (404/405/429/500/503). |

```python
from madinati_client import MadinatiBusinessError

try:
    client.create_contract(...)
except MadinatiBusinessError as e:
    if e.response_code == "467":
        # "Contract already created against this reference number"
        ...
```

## Reference data

`madinati_client.constants` holds every lookup table from the guide
(contract status codes, cancellation reasons, green-driving-event types,
the fixed per-service error-code tables, geo bounds, the 200-record
batch cap) — useful for building UI dropdowns or translating a
`MadinatiBusinessError.response_code` into a human-readable label without
re-typing the guide's tables yourself.

## Tests

```bash
pip install -e ".[test]"
pytest tests/ -v
```

Every test is built from a request/response example printed verbatim in
the guide itself (one per service where the guide provides one), so a
passing suite means the client's parsing matches the documented shapes —
not just what we assumed while writing it.

## What's NOT in this package

- **Credentials**: not published anywhere; request them from the MOMRAH
  integration team (section 3.1.2 of the guide states this explicitly —
  there is no public sandbox login).
- **Retry/backoff policy**: the guide documents a low-looking rate limit
  ("more than 5 successful calls..." → 429) in some of its per-service
  tables; this package does not retry automatically, since the actual
  policy needs confirming with MOMRAH per-service before building retry
  logic around it.