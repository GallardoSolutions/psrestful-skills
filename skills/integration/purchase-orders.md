# Purchase orders

`POST /v1.0.0/suppliers/{supplier_code}/purchase-orders/` sends an order to the supplier. It can make them print, ship and charge for real goods.

## Before you send one

- **Don't send an order on your own initiative,** not even a test. Show the user the full body, the supplier and the environment, and wait for a clear yes.
- **`environment` goes in the body, not in the URL, and defaults to `PROD`.** Without `"environment": "STAGING"`, in capitals, the order is real. A misspelled field name is ignored, so that order is real too.
- **`STAGING` isn't a guarantee.** Some suppliers use the same service for both, so a `STAGING` order can be a real one. The user must check with the supplier before the first test order.
- Mark a test as one everywhere a person reads: `TEST ORDER, DO NOT FILL` in the terms and in each line's description.

To check the code without sending anything, validate the body against the schema in `https://api.psrestful.com/openapi/purchase-order.json`. It has an example of a blank, a sample and a configured order.

## After you send it

- A 200 with a `transactionId` means that the supplier received the order. Save it with your order number. A 200 can also carry an error in `ServiceMessageArray`: code 200 there means a duplicated order that was **not** submitted, and 250 means received with a possible delay. See [supplier-codes.md](supplier-codes.md).
- **After a timeout, a 502, a 504, or a 400 that doesn't say what to correct, the supplier may already have the order.** Never retry automatically. Ask for its status by order number, and have the user check with the supplier. A status search that finds nothing doesn't prove that the order didn't arrive.
- Save the order number before the call, so there's something to search for.

## Building the order

- `GET /v1.0.0/suppliers/{supplier_code}/supported-order-types` says which types the supplier takes: `Blank`, `Sample`, `Simple` or `Configured`.
- For a decorated order, take the location, decoration, color and charge IDs from the product's `pricing-and-configuration`. Don't make up IDs or prices.
- It needs a private key or an OAuth2 token (recommended), and the user's own login for that supplier.
- Guides: https://docs.psrestful.com/llms.txt, under purchase orders.
