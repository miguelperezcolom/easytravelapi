# easytravelapi v2 (draft): hotel availability

Version 2 of the easytravelapi hotel availability API: JSON over HTTP, stateless, exact money.

It evolves v1 with the lessons of building a real engine behind it. The reference implementation is
the search node of
[zero-contention-booking-engine](https://github.com/miguelperezcolom/zero-contention-booking-engine)
(`search-node`), which serves this API on a live demo at
[zcbe-demo.netlify.app/api/v2/destinations](https://zcbe-demo.netlify.app/api/v2/destinations).

Status: **draft**. Availability, valuation and destinations are implemented; pre-booking, booking
and cancellation are being added (see [Pending](#pending)).

## Changes from v1

| v1 | v2 | why |
|---|---|---|
| amounts as `double` | `{"cents": 12345, "amount": 123.45, "currency": "EUR"}` | exact money: `cents` is the value, `amount` is for display only |
| dates as `int` YYYYMMDD | ISO-8601 `yyyy-mm-dd` | standard, unambiguous |
| auth token in the path | `Authorization` header | tokens do not belong in URLs or logs |
| `statusCode`/`msg` in the body | HTTP status + `{"error": "..."}` | standard |
| `bestDeal` = price only | `bestDeal` = plan, room, board, net, selling, tax, total, offers and an opaque `rateId` | the result can be acted upon directly |
| `pricedetails` by hotel + dates | `valuation?rateId=` | stateless; re-priced against current data |
| all results at once | pages, cheapest first (`limit`, `offset`) | a destination can have thousands of hotels; nobody shows them all |
| — | `meta`: hotels evaluated and available, compute time | observability |
| — | `503` when the server is saturated, `429` when a client exceeds its rate | overload is shed immediately instead of queued |

## Conventions

- **Money** is always `{"cents": long, "amount": number, "currency": "EUR"}`. Clients compute with
  `cents`; `amount` is rendered from `cents` for convenience and must not be used for arithmetic.
- **Dates** are `yyyy-mm-dd`. Stays are `[checkin, checkout)`: `checkout` is the departure day.
- **Occupancy** of one room: adults, then each child's age, separated by `-` (`2`, `2-5-9`).
- **Errors**: `400` invalid parameters or malformed `rateId`, `404` unknown hotel, `409` the option is
  no longer available, `429` too many requests from this client, `503` server saturated (retry
  later; `Retry-After` header). Body: `{"error": "message"}`.

## Endpoints

### `GET /v2/destinations`

```json
{"destinations":[{"id":2,"name":"Valle Blanco","hotels":100}],"firstDate":"2027-01-01","lastDate":"2027-12-31"}
```

### `GET /v2/hotel/available`

The cheapest option of every available hotel of a destination, as pages sorted by total price,
cheapest first. Every hotel of the destination is evaluated for every request; only the page is
returned. An unknown destination returns an empty list.

| parameter | example | notes |
|---|---|---|
| `destination` | `2` | required, destination id |
| `checkin`, `checkout` | `2027-07-10`, `2027-07-17` | required, 1 to 60 nights |
| `occupancy` | `2-5` | required, one room: adults, then child ages |
| `rooms` | `2` | optional, identical rooms with that occupancy (default 1) |
| `channel` | `0` | optional, sales channel (web, mobile, OTA, wholesale…; default 0) |
| `market` | `0` | optional, source market of the customer (default 0) |
| `bookingDate` | `2027-03-01` | optional, default today; drives release, early booking, last minute |
| `limit`, `offset` | `20`, `40` | optional, page size (server-capped) and position (default 50, 0) |

```json
{"hotels":[{"hotelId":93,"hotelName":"Resort Coral de Plata","stars":2,
   "bestDeal":{"rateId":"h93.p1.r1.b0.21009.7.20785.1.0.0.2.5",
     "planId":1,"planName":"Non-refundable","roomId":"DBL","roomName":"Double",
     "boardId":"SA","boardName":"Room only",
     "net":{"cents":17700,"amount":177.00,"currency":"EUR"},
     "selling":{"cents":17700,"amount":177.00,"currency":"EUR"},
     "tax":{"cents":0,"amount":0.00,"currency":"EUR"},
     "total":{"cents":17700,"amount":177.00,"currency":"EUR"},
     "refundable":false,"onRequest":false,"offers":[]}}],
 "minPrice":{"cents":17700,"amount":177.00,"currency":"EUR"},
 "maxPrice":{"cents":96093,"amount":960.93,"currency":"EUR"},
 "meta":{"hotelsEvaluated":100,"hotelsAvailable":98,"offset":0,"returned":1,"computeNanos":18400}}
```

- `net` is what the hotel charges, `selling` adds the channel's markup on net rates (equal to `net`
  on commissionable rates), `tax` is the tourist tax paid on top, `total` = `selling` + `tax`.
- `offers` lists the offers applied (`{"type","effect","value"}`), already included in the prices.
- `minPrice` and `maxPrice` are over all available hotels, not just the page.
- `rateId` is opaque to clients: it identifies the hotel, plan, room, board, stay, booking date,
  rooms, channel, market and occupancy, so the option can be priced again later without state on the
  server.

### `GET /v2/hotel/valuation?rateId=...`

Night-by-night breakdown of one option, priced again against current data. Its `total` equals the
`bestDeal.total` the `rateId` came from as long as the contract has not changed.

```json
{"rateId":"h93.p1.r1.b0.21009.7.20785.1.0.0.2.5","hotelId":93,"hotelName":"Resort Coral de Plata",
 "planId":1,"planName":"Non-refundable","roomId":"DBL","roomName":"Double","boardId":"SA",
 "boardName":"Room only","rooms":1,"extraAdults":0,"refundable":false,"onRequest":false,"offers":[],
 "nights":[{"date":"2027-07-10","base":{...},"extraAdultsAmount":{...},"children":{...},
            "offer":{...},"packages":{...},"nightTotal":{...}}],
 "stayOffer":{...},"stayPackages":{...},
 "net":{...},"markup":{...},"selling":{...},"tax":{...},"total":{...},
 "cancellation":[{"deadlineFrom":"BOOKING","days":0,"basis":"FULL","value":0}]}
```

- Per-night amounts are rounded one by one for display; `total` is rounded once from the exact sum,
  so the nights may differ from it by a cent.
- `cancellation` tiers: from a deadline (`ARRIVAL` or `BOOKING` minus `days`, or an `ABSOLUTE`
  date), a penalty of `NIGHTS` (value = nights), `PERCENT` (value in basis points), `FLAT` (cents) or
  `FULL`.

## Pending

- Pre-booking (price and inventory held for a few minutes), booking and cancellation: being added
  in the reference implementation; they will be documented here with test-mode responses.
- Mixed occupancies in one request (today: `rooms` identical rooms).
- `rates`: all options of one hotel.
- An OpenAPI 3 document generated from this draft.
