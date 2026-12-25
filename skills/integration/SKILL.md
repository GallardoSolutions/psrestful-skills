---
name: integration
description: Integrate with the PSRESTful API, the REST and JSON API in front of PromoStandards suppliers in the promotional products industry. Use when writing or debugging code that calls api.psrestful.com, or that needs promotional product data from suppliers through PSRESTful - products, stock, prices, decorations, images, purchase orders, order status, shipment tracking and invoices - for an ERP, an online store, a quoting tool or a sync job.
---

# PSRESTful API integration

PSRESTful puts one REST API with JSON answers in front of the PromoStandards SOAP services of promotional product suppliers. It also has routes of its own, under `/extra/v2`, that search products across suppliers and return a supplier's stock in pages.

- Base URL: `https://api.psrestful.com`
- Supplier routes: `/v{version}/suppliers/{supplier_code}/...`, where the version is the PromoStandards service version, such as `v2.0.0`.

## Look routes up, don't guess them

This skill has what's easy to get wrong. For exact routes, parameters and fields, read the live reference before you write a call:

1. `https://api.psrestful.com/llms.txt`: short, and links to one OpenAPI document for each topic.
2. The topic's document, such as `https://api.psrestful.com/openapi/inventory.json`. Read that one and not `/openapi.json`, which is about 1 MB.
3. `https://docs.psrestful.com/llms.txt`: the guides.

If a route or a parameter isn't there, it doesn't exist. The API ignores a query parameter it doesn't know, so a misspelled filter gives unfiltered data and no error.

## Rules that prevent the usual mistakes

1. **A 200 can be a supplier's error.** Check the message field before you use the data. See [responses.md](responses.md), and [supplier-codes.md](supplier-codes.md) for what each code means.
2. **A purchase order is real unless you say otherwise, and sometimes even then.** Never send one without the user's clear approval. See [purchase-orders.md](purchase-orders.md).
3. **Unknown stock isn't zero.** A missing or null quantity means the supplier didn't say.
4. **Supplier codes have exact capitals.** Get them from `code` in `GET /extra/v2/suppliers`.
5. **`product_id` is the supplier's own ID.** The routes with `{extra_id}` take PSRESTful's numeric ID. They aren't interchangeable. For a supplier's ID that contains `/`, send it in `real_product_id` too.
6. **Ask which versions a supplier has.** `GET /services/{supplier_code}` lists its services and versions, needs no key and saves failed calls.
7. **Every call counts against a daily limit** that the whole account shares. Use one request for each product, not for each part, and keep what you fetch.
8. **Keys stay out of the code.** Read them from the environment, and never print or commit them.

## Authentication

| Where the code runs | Use |
|---|---|
| Server, reading data | `X-API-Key: <private key>`, or an OAuth2 token |
| Server, purchase orders and account management | An OAuth2 token is recommended. A private key works too |
| Web page | A public key in `pub_api_key=<key>`, only from the origins allowed on the account |

- **OAuth2:** `POST https://auth.psrestful.com/oauth/token` with `grant_type=client_credentials`, `audience=psrestful`, and the client ID and secret of a Developer App. Send `Authorization: Bearer <token>`. Keep the token until it's close to expiring (24 hours) instead of asking for one per request.
- **A public key can't** read prices, orders, shipments, invoices or company data, or send purchase orders.
- `GET /me` tells which account a key belongs to and doesn't count against the limit. Use it to test a key.
- **The user's own supplier login** is needed for purchase orders, order status, shipments, invoices and `Customer` prices. They add it in the dashboard or through `/extra/v2/credentials/`. Never ask for a supplier's password in the chat.

## Which route for which job

| Job | Route |
|---|---|
| Find products across suppliers | `GET /extra/v2/products?search=...` |
| List a supplier's products | `GET /v2.0.0/suppliers/{code}/sellable-products` (one row per part, so remove repeated product IDs) |
| Stock of many products | `GET /extra/v2/inventory/{code}`, in pages. It's stored data: `lastCheckedAt` says how old |
| Stock of one product now | `GET /v2.0.0/suppliers/{code}/inventory/{product_id}` |
| Prices | `GET /v1.0.0/suppliers/{code}/fob-points/{product_id}`, then `.../pricing-and-configuration/{product_id}` |
| Images | `GET /v1.1.0/suppliers/{code}/medias/{product_id}` |
| Status of an order | `GET /v2.0.0/suppliers/{code}/order-status?query_type=PO_SEARCH&reference_number=...` |
| Tracking numbers | `GET /v2.0.0/suppliers/{code}/order-shipment-notifications?query_type=PO_SEARCH&reference_number=...` |

The `/extra/v2` product and stock routes come with the Premium plan and up. The supplier routes come with every plan.

## Reference files

- [responses.md](responses.md): answer shapes, the three places an error can be, HTTP codes, limits and retries
- [supplier-codes.md](supplier-codes.md): the PromoStandards codes in `ServiceMessage` and `ErrorMessage`, by service, and what to do with each
- [recipes.md](recipes.md): stock sync, order tracking, prices and catalog import, with code
- [purchase-orders.md](purchase-orders.md): read before writing any code that sends an order
- [product-images.md](product-images.md): matching images to colors when suppliers fill in the data differently
