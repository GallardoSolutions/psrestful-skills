# Answers, errors and limits

## Shapes

The supplier routes keep the PromoStandards names. Lists are wrapped: `ProductSellableArray.ProductSellable[]`, `Inventory.PartInventoryArray.PartInventory[]`. Any wrapper can be `null`, so read them defensively:

```python
parts = ((data.get("Inventory") or {}).get("PartInventoryArray") or {}).get("PartInventory") or []
```

- **Quantities are objects with text:** `quantityAvailable.Quantity.value` is `"3261"`, with a unit in `uom`.
- **Prices are text:** `"12.9500"`. Use a decimal type, not a float.
- `/extra/v2` lists are different: `results[]` with `count`, `page` and `total_pages`. Ask for `page=2` and so on until `total_pages`.

## A 200 with an error inside

A supplier that doesn't know the product, or has nothing for the question, often answers 200 with a message and no data. The field depends on the service:

| Routes | Message field |
|---|---|
| Products, stock 2.0.0, order status 2.0.0, shipments 2.0.0, invoices, purchase orders | `ServiceMessageArray.ServiceMessage[]` with `code`, `description`, `severity` |
| Prices, FOB points, charges, decoration locations and colors | `ErrorMessage` with `code` and `description` |
| Images | `errorMessage`, with a small `e` |

`severity` can be `Information` or `Warning` next to good data, so treat a message as a failure only when it's an `Error` or the data is missing. The codes depend on the service: see [supplier-codes.md](supplier-codes.md). In a sync, log the product and go on, except for a login code (100, 104, 105 or 110): then stop. One bad product must not stop the rest.

## HTTP codes

| Code | Meaning | What to do |
|---|---|---|
| 400 | The supplier refused the request, or its answer couldn't be read | Read `message`. Don't retry as is |
| 401 | The OAuth2 token expired, or lacks `audience=psrestful` | Get a new token |
| 403 with `detail` | No key, a key that isn't valid, or no login for this supplier | Fix the setup |
| 403 with `"code": "supplier_login_paused"` | The supplier refused the user's login more than once | Stop until `retry_at`, or correct the login. Never retry in a loop |
| 404 | The supplier isn't available, or lacks this version of the service | Check `GET /services/{supplier_code}` |
| 422 | A parameter is missing or wrong; `detail` names it | Fix the call |
| 429 with a `Retry-After` header, or `"code": "supplier_rate_limited"` | The supplier wants fewer calls | Wait `retry_after` seconds and repeat the call |
| 429 with `detail` | The account used its calls for the day | Stop until 00:00 UTC. Retrying doesn't help |
| 502, 504 | The supplier failed or was slow | Retry a **GET** a few times, waiting longer each time. Never repeat a purchase order |

Some suppliers are slow. Allow 60 seconds for a call.

## Daily limit

Counted answers carry `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` (a Unix time). Accounts with no limit don't get them. The limits are in https://docs.psrestful.com/rate-limits. The Free plan has 10 calls a day, so work with one product while you develop, and save the answer to a file instead of calling again.

PSRESTful keeps supplier answers for a while, stock included. https://docs.psrestful.com/caching has the time for each service.
