---
title: Errors
slug: errors
order: 3
description: The error envelope, the HTTP status codes, and every error code the API returns.
tags: [api, errors, status-codes, troubleshooting]
---

# Errors

## Error envelope

Every API error has the same flat JSON shape, with no `data` wrapper:

```json
{
  "error": "insufficient_permissions",
  "message": "Insufficient permissions",
  "details": { }
}
```

| Field | Type | Description |
| --- | --- | --- |
| `error` | string | Stable machine-readable code from the lists below. Match on this, not on `message`. |
| `message` | string | Human-readable description. It can change. |
| `details` | object | Present for some errors only. The code's description says when. |

The OAuth endpoints (`/api/oauth/token`, `/api/oauth/revoke`) use the OAuth error shape instead:
`{"error": "...", "error_description": "..."}`.

## HTTP status codes

| Status | Meaning |
| --- | --- |
| `400 Bad Request` | The request can't be handled as sent. |
| `401 Unauthorized` | No API key was sent, or the key is not valid. |
| `402 Payment Required` | A plan limit, an overdue invoice, or a missing card stops the request. |
| `403 Forbidden` | The key or its user may not do this, or the organization is closed. |
| `404 Not Found` | The path or the resource doesn't exist, or belongs to another organization. |
| `405 Method Not Allowed` | The path doesn't take this HTTP method. |
| `409 Conflict` | The request conflicts with what is happening now, such as a key rotation. |
| `410 Gone` | The route is retired. |
| `422 Unprocessable Entity` | The request failed validation or a key proof check. |
| `429 Too Many Requests` | Retry after the seconds in the `Retry-After` header. See [Rate limiting](rate-limiting-and-pagination). |

## Error codes

### Authentication and access

| Code | Status | Meaning |
| --- | --- | --- |
| `unauthenticated` | 401 | No API key was sent, or a connected app's key is unknown or revoked. |
| `invalid_token` | 401 | The API key is unknown, expired, or not an API key. |
| `invalid_authentication` | 401 | The server couldn't tell which kind of API key was sent. |
| `no_authenticated_user` | 401 | The operation needs a user, and the key has none. |
| `connection_key` | 403 | A connected app's key was used outside its own connection. |
| `app_disabled` | 403 | The connected app is turned off. |
| `two_factor_required` | 403 | The organization requires two-factor authentication on the key's user. |
| `insufficient_permissions` | 403 | The key lacks the scope, or its user lacks the role, for this action. |
| `user_not_in_organization` | 403 | The key's user is not a member of the organization. |
| `token_not_in_organization` | 403 | The API key named in the path belongs to another organization. |
| `organization_not_found` | 404 | The organization doesn't exist. |
| `token_creator_not_found` | 404 | The user who created the key no longer exists. |

### Organization state and plan

| Code | Status | Meaning |
| --- | --- | --- |
| `organization_suspended` | 403 | The organization is suspended. |
| `organization_locked` | 403 | The organization is over its plan limits. Billing stays reachable. |
| `organization_cancelled` | 403 | The organization is cancelled. |
| `payment_overdue` | 402 | The organization is suspended until its overdue invoices are paid. Billing stays reachable. |
| `plan_limit_exceeded` | 402 | The organization is over a plan limit or its monthly API allowance. `details` holds the usage. |
| `limit_exceeded` | 403 | Creating this would go past a plan limit. |

### Requests

| Code | Status | Meaning |
| --- | --- | --- |
| `validation_failed` | 422 | The request body or query failed validation. `errors` lists the problems by field. |
| `not_found` | 404 | The path, or the resource it names, doesn't exist. |
| `method_not_allowed` | 405 | The path doesn't take this HTTP method. |
| `unsupported_api_version` | 400 | The `X-API-Version` header names a version this server doesn't serve. |
| `legacy_route_sunset` | 410 | The long-format route is retired. Use the short `/api/v1/{organization}/...` form. |
| `rate_limit_exceeded` | 429 | Too many requests. Retry after the seconds in the `Retry-After` header. |
| `rate_limited` | 429 | A connected app's connection is calling too often. |
| `internal_error` | 400 | The server failed while handling the request. |
| `unknown_error` | 4xx | The server sent an error without naming it. |

### Secrets, keys and history

| Code | Status | Meaning |
| --- | --- | --- |
| `invalid_parameter_combination` | 422 | The query combines parameters that can't be used together. |
| `content_required_for_old_key` | 422 | Restoring a version under an older key needs it re-encrypted under the current key. `details` holds the older key's descriptor. |
| `version_protected` | 422 | This version can't be deleted. |
| `version_locked` | 403 | The version is outside the plan's history window. |
| `rotation_in_progress` | 409 | A key rotation is running on this project. |
| `key_rotation_failed` | 400 | The key rotation failed. |
| `no_active_encryption_key` | 400 | The project has no active encryption key. |
| `key_proof_required` | 422 | The project's key has no proof stored. Rotate the key; a project with no secrets takes the proof of its first push. |
| `key_proof_mismatch` | 422 | The key proof doesn't match the project's key. |
| `key_proof_client_outdated` | 422 | No `v2:` key proof was sent. Update the CLI or SDK. |
| `project_create_failed` | 422 | The project couldn't be created. |
| `project_update_failed` | 422 | The project couldn't be updated. |
| `project_delete_failed` | 422 | The project couldn't be deleted. |
| `target_update_failed` | 422 | The target couldn't be updated. |
| `target_delete_failed` | 422 | The target couldn't be deleted. |
| `environment_update_failed` | 422 | The environment couldn't be updated. |
| `environment_delete_failed` | 422 | The environment couldn't be deleted. |

### Connected apps

| Code | Status | Meaning |
| --- | --- | --- |
| `client_managed` | 409 | Only the customer holds the project's key now, so the connection can't read its values. |
| `connection_gone` | 404 | What the connection reads was deleted. |
| `not_flat` | 422 | The values are not a flat list of names and values. |

### Billing

| Code | Status | Meaning |
| --- | --- | --- |
| `plan_change_not_allowed` | 422 | The plan or billing interval can't be chosen. The message says why. |
| `payment_required` | 402 | A saved card is needed first. |
| `no_active_subscription` | 404 | There is no subscription to cancel. |
| `already_cancelling` | 409 | The subscription is already cancelled. |
| `cancellation_failed` | 422 | The subscription couldn't be cancelled. |
| `not_cancelling` | 409 | There is no cancellation to undo. |
| `no_pending_change` | 404 | There is no scheduled plan change. |
| `cards_not_supported` | 422 | Cards can't be added for this organization. |
| `payment_method_rejected` | 422 | The card couldn't be saved. |
| `payment_method_not_found` | 404 | The payment method doesn't exist. |
| `pdf_unavailable` | 404 | The invoice has no PDF yet. |
| `invoice_not_payable` | 422 | The invoice can't be paid by card. |
| `note_not_added` | 422 | The bank transfer note couldn't be added. |
| `funding_failed` | 402 | The card charge for the credit failed. |

## Validation errors

A `validation_failed` error also lists the problems by field in `errors`:

```json
{
  "message": "The name field is required.",
  "error": "validation_failed",
  "errors": {
    "name": ["The name field is required."]
  }
}
```
