# Recipes

The examples are in Python 3 with no packages to install. All use this helper:

```python
import json, os, time, urllib.error, urllib.parse, urllib.request

BASE = os.environ.get("PSRESTFUL_BASE_URL", "https://api.psrestful.com")


def get(path, **params):
    url = f"{BASE}{path}"
    query = urllib.parse.urlencode({k: v for k, v in params.items() if v is not None}, doseq=True)
    request = urllib.request.Request(
        f"{url}?{query}" if query else url,
        headers={"X-API-Key": os.environ["PSRESTFUL_API_KEY"], "Accept": "application/json"},
    )
    for attempt in range(4):
        try:
            with urllib.request.urlopen(request, timeout=60) as response:
                return json.load(response)
        except urllib.error.HTTPError as error:
            body = error.read().decode(errors="replace")
            throttled = error.code == 429 and "supplier_rate_limited" in body
            if attempt == 3 or not (throttled or error.code in (502, 504)):
                raise RuntimeError(f"HTTP {error.code} on {path}: {body[:300]}") from None
            time.sleep(int(error.headers.get("Retry-After") or 2 ** (attempt + 1)))


def part_of_path(value):
    return urllib.parse.quote(value, safe="")
```

## Stock of a whole supplier

With the Premium plan or higher, read the stored stock. It takes a few calls instead of one for each product:

```python
def stock(supplier):
    page = 1
    while True:
        data = get(f"/extra/v2/inventory/{part_of_path(supplier)}", page=page, page_size=500)
        for row in data["results"]:
            places = row["inventoryByLocation"] or []
            quantity = sum(place["qty"] for place in places) if places else None  # None: no stock given
            yield row["productId"], row["partId"], quantity
        if page >= data["total_pages"]:
            return
        page += 1
```

Stored stock can't tell "0" from "the supplier didn't say" for a location: both are 0. When that matters, such as before you hide a product, check the part with the call for one product below.

After the first full read, send `last_modified__since=1h` (or `30m`, `2d`) to get only what changed. If the list comes back empty, the supplier's stock isn't stored: ask for each product instead.

On any plan, one call for each product:

```python
def live_stock(supplier, product_id):
    data = get(f"/v2.0.0/suppliers/{part_of_path(supplier)}/inventory/{part_of_path(product_id)}")
    inventory = data.get("Inventory")
    if not inventory:
        print(product_id, "no stock:", data.get("ServiceMessageArray"))
        return
    for part in (inventory.get("PartInventoryArray") or {}).get("PartInventory") or []:
        quantity = ((part.get("quantityAvailable") or {}).get("Quantity") or {}).get("value")
        yield part["partId"], quantity  # None: unknown, not 0
```

Get the product IDs from `/v2.0.0/suppliers/{code}/sellable-products` and remove the repeated ones. Suppliers on Inventory 1.2.1 have another answer shape: check `/services/{code}` first, and the inventory OpenAPI document for its fields.

## Order status and tracking

Two calls, both by the user's purchase order number: `query_type=PO_SEARCH&reference_number=<number>`. They need the user's own login for that supplier.

- **Status** is in `OrderStatusArray.OrderStatus[].OrderStatusDetailArray.OrderStatusDetail[].status`, such as `inProduction`, `partiallyShipped` or `shipped`. One purchase order can have several details, one for each sales order.
- **Tracking** is deep: `OrderShipmentNotificationArray.OrderShipmentNotification[].SalesOrderArray.SalesOrder[].ShipmentArray.Shipment[].PackageArray.Package[]`, with `trackingNumber` and `FreightDetails.carrier`. Go through every level: an order can have many shipments and packages.
- An order that hasn't shipped has a message and no shipments. That isn't an error to show as a failure.
- To follow many orders, ask once for all of them: `LAST_UPDATE_SEARCH` with `status_timestamp` for status, `SHIP_DATE_SEARCH` with `shipment_date_timestamp` for shipments.

## Prices

Pricing needs an FOB point (where the product ships from) and a currency, so it takes two steps:

1. `fob-points/{product_id}`: take `fobId`, and a currency from its `CurrencySupportedArray`.
2. `pricing-and-configuration/{product_id}` with `fob_id`, `currency`, `price_type` and `configuration_type`.

- `price_type`: `List` is the published price, `Net` is the supplier's general price to distributors, and `Customer` is the user's negotiated price, with their own supplier login. Ask which one the user means. Never show `Net` or `Customer` prices to shoppers.
- `configuration_type`: `Blank` or `Decorated`. **The default is `Decorated`.** To compare both, make two calls.
- The breaks are in `Configuration.PartArray.Part[].PartPriceArray.PartPrice[]`: `minQuantity` and `price`. **They come in no fixed order, so sort them,** and check `priceEffectiveDate` and `priceExpiryDate`.
- A decorated price may not include the decoration. Setup and run charges are in `LocationArray.Location[].DecorationArray.Decoration[].ChargeArray.Charge[]`, each with its own breaks. `decorationsIncluded` on the location says how many are included.

## Catalog import

1. List the products once. Then use `products-modified-since?since=2026-01-15T00:00:00` to update only what changed.
2. For each product: `products/{id}` for details, `medias/{id}` for images, and prices as above.
3. A PromoStandards part is one color and size. Decide with the user whether each part is a variant in their system.
4. Save the supplier's `productId` and `partId`. Stock, prices and orders all use them.
5. Count the calls before you start: products × calls for each product, against the daily limit.
6. Save progress, so a job that reaches the limit goes on the next day instead of starting again.
