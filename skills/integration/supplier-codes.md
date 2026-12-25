# Supplier codes

PromoStandards defines the codes that a supplier sends in `ServiceMessageArray`, `ErrorMessage` or `errorMessage`. They're not HTTP codes: they usually come inside a 200.

**The same number means different things in different services.** On a purchase order, 200 is a duplicated order. On order status, it's a missing `queryType`. Always look a code up together with the service.

The full tables are at https://docs.psrestful.com/standards/standardized-codes. Each service's page has its own, such as https://docs.psrestful.com/standards/product-data-2.0.0.

## Shared by the services

| Code | Meaning | What to do |
|---|---|---|
| 100, 104, 105, 110 | The supplier refused the login, or the account may not use this service | Stop, and have the user check their login with that supplier. Retrying can lock the account |
| 115 | Version not found | Ask `GET /services/{supplier_code}` for the versions |
| 120 | A required field is missing. The description names it | Fix the request |
| 125 | Not supported | Don't call that method again for this supplier, unless the description says it's a temporary limit |
| 999 | General error | Read the description: some suppliers use it for "not found". If not, try a GET later |

## By service

| Service | Codes |
|---|---|
| Product data | 130 product not found, 135 product color, 140 part, 145 part color, 150 part size |
| Images | The same as product data, 155 invalid date, 160 no results |
| Prices | 400 product not found, 401 currency, 402 price type, 403 FOB point, 404 and 405 localization, 406 configuration type |
| Stock 2.0.0 | 600 product not found, 610 data violation, 620 field not supported, 630 part not found |
| Stock 1.2.1 | 200 product not found, 205 product color, 210 product size |
| Order status | 130 function not supported, 200 and 210 `queryType`, 212 to 214 not available, 220 no orders found, 230 no issue found, 240 issue already resolved, 250 invalid date |
| Shipments | 300 `queryType`, 301 reference number not found, 302 invalid date |
| Invoices | 901 and 902 `queryType`, 903 no invoices found |
| Company data | 300 no data |
| Purchase orders | 200 duplicated, **not submitted**. 210 data violation. 220 field not supported. 230 field partly supported. 240 not supported by the Simple type. **250 received,** but may be delayed |

For prices, 406 often means that the product has no `Blank` or no `Decorated` price. Try the other `configuration_type`, and tell the user which one they got.

## What suppliers really send

Suppliers don't always follow the tables, so don't build logic on an exact code alone:

- **"Not found" has many codes.** Stock can answer 160, prices 130, and images 999. Treat a "not found" code from any table, with no data, as "this supplier has nothing for it".
- **200 on products or stock can mean "discontinued".** Read the description before you call it an error.
- **Purchase orders can bring codes that aren't in the table.** One supplier's 299 comes with accepted, partly accepted and refused orders. Never decide from the code: read the description, show it to the user, and don't send the order again before the supplier confirms.
- **Keep the code, the description and the service in your log.** Descriptions vary by supplier, and a supplier's support team will ask for them. They can contain account details, so don't show them to shoppers.
