---
title: Billing
slug: billing
order: 11
description: Read and change the plan, cancel or resume the subscription, manage payment methods, pay invoices, add credit, and read usage through the billing API.
tags: [api, billing, subscriptions, invoices, payment-methods]
---

# Billing

The billing API does what the Billing page in the dashboard does. Every endpoint is under
`/api/v1/organizations/{organization}/billing`, and the plan catalog is at `/api/v1/plans`.

- Reading needs `billing:read`. Changing anything needs `billing:write`, and API overage needs
  `billing:overage`. Listing payment methods needs `billing:write`, as in the dashboard.
- Billing stays reachable while an organization is locked over its plan limits or suspended for an
  overdue invoice, so it can upgrade or pay. It is closed while the organization is suspended for
  review or cancelled.
- Billing calls don't count against the monthly API allowance.
- Amounts are in cents, unless a field says otherwise.
- Errors use the usual shape, `{ "error": "<code>", "message": "..." }`.

## Plans

| Method | Path | Scope | Description |
| --- | --- | --- | --- |
| `GET` | `/api/v1/plans` | — | Every active plan, cheapest first. |
| `GET` | `.../billing/plans` | `billing:read` | The plans this organization can move to. |

## Subscription

| Method | Path | Scope | Description |
| --- | --- | --- | --- |
| `GET` | `.../billing/subscription` | `billing:read` | Plan, billing interval, status, period end, and any cancellation or scheduled change. |
| `PUT` | `.../billing/subscription` | `billing:write` | Change the plan or the billing interval. |
| `DELETE` | `.../billing/subscription` | `billing:write` | Cancel at the end of the term. |
| `POST` | `.../billing/subscription/resume` | `billing:write` | Undo a cancellation before the term ends. |
| `DELETE` | `.../billing/subscription/pending-change` | `billing:write` | Drop a scheduled plan change. |

A plan change follows the dashboard's rules:

- Enterprise plans are arranged with us.
- The organization's usage must fit the new plan.
- A paid plan needs a saved card, unless the organization pays by bank transfer.
- Moving from yearly to monthly waits for the end of the current term. The answer then has
  `meta.applied: false` and a `pending_change`.

```bash
curl -X PUT https://api.dotenv.cloud/api/v1/organizations/01ARZ3NDEKTSV4RRFFQ69G5FAV/billing/subscription \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "plan_id": 3, "billing_interval": "year" }'
```

Cancelling keeps the plan until the end of the paid term. After that the organization moves to
Free and nothing more is charged. Until then, `cancelling` is `true` and `ends_at` gives the date.

| Error | Status | When |
| --- | --- | --- |
| `plan_change_not_allowed` | 422 | The plan or interval can't be chosen. The message says why. |
| `payment_required` | 402 | A paid plan needs a saved card first. |
| `no_active_subscription` | 404 | There is no subscription to cancel. |
| `already_cancelling` | 409 | The subscription is already cancelled. |
| `not_cancelling` | 409 | There is no cancellation to undo. |
| `no_pending_change` | 404 | There is no scheduled change. |

## Payment methods

| Method | Path | Scope | Description |
| --- | --- | --- | --- |
| `GET` | `.../billing/payment-methods` | `billing:write` | Saved payment methods. |
| `POST` | `.../billing/payment-methods/setup` | `billing:write` | Start adding a card. |
| `POST` | `.../billing/payment-methods` | `billing:write` | Save the card, `{ "payment_method_id": "..." }`. The first one becomes the default. |
| `PUT` | `.../billing/payment-methods/{paymentMethod}/default` | `billing:write` | Make it the default. |
| `DELETE` | `.../billing/payment-methods/{paymentMethod}` | `billing:write` | Remove it. The default can't be removed. |

Card details never reach dotEnv. `setup` returns the data your client needs to confirm the card
with the card provider. After that, save the confirmed card's ID with `POST payment-methods`.

## Invoices

| Method | Path | Scope | Description |
| --- | --- | --- | --- |
| `GET` | `.../billing/invoices` | `billing:read` | Invoices, newest first, 25 per page. |
| `GET` | `.../billing/invoices/{invoice}` | `billing:read` | One invoice, with its items and transactions. |
| `GET` | `.../billing/invoices/{invoice}/pdf` | `billing:read` | The invoice PDF. |
| `POST` | `.../billing/invoices/{invoice}/payment` | `billing:write` | Start a card payment. Returns `payment_id` and `client_secret` for your client to confirm. |
| `POST` | `.../billing/invoices/{invoice}/bank-transfer-note` | `billing:write` | Tell us about a bank transfer, `{ "note": "..." }`. |
| `GET` | `.../billing/invoices/{invoice}/proofs` | `billing:read` | Uploaded payment proofs. |
| `POST` | `.../billing/invoices/{invoice}/proofs` | `billing:write` | Upload a proof (multipart `proof`; PDF, PNG or JPG, up to 10 MB). |
| `DELETE` | `.../billing/invoices/{invoice}/proofs/{proof}` | `billing:write` | Delete a proof you uploaded. |

Proofs apply to open invoices paid by bank transfer, up to 5 per invoice. An organization that
pays by bank transfer gets `invoice_not_payable` from `payment`.

```bash
curl -X POST https://api.dotenv.cloud/api/v1/organizations/01ARZ3NDEKTSV4RRFFQ69G5FAV/billing/invoices/42/proofs \
  -H "Authorization: Bearer <token>" -H "Accept: application/json" \
  -F "proof=@receipt.pdf"
```

## Credit

| Method | Path | Scope | Description |
| --- | --- | --- | --- |
| `GET` | `.../billing/credits` | `billing:read` | Balance, bank transfer details, and credit history. |
| `POST` | `.../billing/credits` | `billing:write` | Add funds with a saved card, `{ "amount": 25, "payment_method_id": "..." }`. |

`amount` is in dollars, from 0.50 to 10,000. To retry a top-up safely, send the same
`Idempotency-Key` header, so the card is charged once.

## Usage and API overage

| Method | Path | Scope | Description |
| --- | --- | --- | --- |
| `GET` | `.../billing/usage` | `billing:read` | Usage this period against the plan limits. |
| `GET` | `.../billing/overage` | `billing:overage` | Overage settings, the allowance, and this month's calls. |
| `PUT` | `.../billing/overage` | `billing:overage` | Turn overage on or off and set the monthly cap, `{ "enabled": true, "cap_cents": 5000 }`. |

## Rate limits

Each change has its own hourly limit per organization, for example 10 plan changes, 5
cancellations, 5 card changes and 3 payments. See
[Rate limiting and pagination](rate-limiting-and-pagination).
