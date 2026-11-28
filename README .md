# Restful Booker – API Testing with Postman

Manual and automated API tests for the [Restful Booker](https://restful-booker.herokuapp.com) practice API, built with **Postman**.

## What this project covers

| Area | Details |
|---|---|
| **CRUD** | Create (POST), Read (GET), Update (PUT + PATCH), Delete (DELETE) |
| **Authentication** | Token via `POST /auth`, sent as a `Cookie` header |
| **Variables** | `{{baseUrl}}`, `{{token}}`, `{{bookingid}}`, so nothing is copied by hand |
| **Scripts** | Post-response scripts save the token and booking ID automatically |
| **Assertions** | Status codes, response time, response body fields |
| **Localization** | Arabic name (UTF-8) saved and returned correctly |
| **Negative testing** | Missing token, expired token, empty body, deleting twice, invalid IDs |
| **Regression suite** | End-to-end booking flow run with the Collection Runner |

## Automated flow (Collection Runner)

The first five requests run in order and pass data to each other through variables:

| # | Request | Checks |
|---|---|---|
| 1 | `POST /auth` – token | Status 200, token is a string |
| 2 | `POST /booking` – create booking | Status 200, booking ID is a number, Arabic first name saved correctly |
| 3 | `GET /booking/{{bookingid}}` | Status 200 |
| 4 | `DELETE /booking/{{bookingid}}` | Status 200 (**fails on purpose**: see BUG-01) |
| 5 | `GET /booking/{{bookingid}}` – verify delete | Status 404 |

**Latest run:** 8 tests · 7 passed · 1 failed (known bug) · about 1.3 s

## Bugs found

| ID | Title | Expected | Actual | Severity |
|---|---|---|---|---|
| BUG-01 | DELETE returns wrong status code | 200 OK or 204 No Content | 201 Created | Low |
| BUG-02 | Deleting an already deleted booking reports success | 404 Not Found | 201 Created | Medium |
| BUG-03 | Creating a booking with an empty body crashes the server | 400 Bad Request | 500 Internal Server Error | Medium–High |

Each bug was reproduced more than once and confirmed with a follow-up GET request.

## Observations

| ID | Observation |
|---|---|
| OBS-01 | DELETE without a token returns 403 Forbidden. 401 Unauthorized is more accurate when no credentials are sent. The delete is still blocked correctly. |
| OBS-02 | The test environment resets its data every 10 minutes, so dependent requests must run back to back. This can cause flaky results if a booking created earlier is checked later. |

## How to run

The collection is saved in Postman's local file format, in the `Restful Booker` folder.

1. Install the [Postman](https://www.postman.com/downloads/) desktop app.
2. Download or clone this repository.
3. In Postman's **Local mode**, open the repository folder. Postman detects the **Restful Booker** collection.
4. Click **⋯** next to the collection → **Run**.
5. Keep the first five requests selected, in the order above → **Start run**.

## Tools

Postman · Collection Runner · JavaScript (Postman test scripts) · Git & GitHub

## Author

**Mariam Fayed**, Junior QA Tester · Arabic / English / German
