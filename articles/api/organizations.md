---
title: Organizations
slug: organizations
order: 5
description: List, read, create, update, and delete organizations, plus the current-organization and member endpoints.
tags: [api, organizations, members]
---

# Organizations

An organization is the top-level container for projects, members, billing, and API tokens. It is
identified by a 26-character ULID.

## Endpoints

| Method | Path | Scope | Description |
| --- | --- | --- | --- |
| `GET` | `/api/v1/organizations` | — (auto-scoped) | List organizations the principal can access. |
| `POST` | `/api/v1/organizations` | — (any authenticated principal) | Create a new organization. |
| `GET` | `/api/v1/organizations/{organization}` | `organization:read` | Get an organization by ULID. |
| `PUT` / `PATCH` | `/api/v1/organizations/{organization}` | `organization:update` | Update an organization. |
| `DELETE` | `/api/v1/organizations/{organization}` | `organization:delete` | Delete an organization. |
| `GET` | `/api/v1/organization` | — (token's org) | Get the organization tied to the current organization token. |

> **Why some endpoints have no scope gate:** the list endpoint is automatically scoped to the
> authenticated principal (an org token sees only its own organization; a user token sees the
> user's organizations). Creating an organization has no pre-existing org to gate on, so any
> authenticated principal may create one and becomes its owner. The single-org `/api/v1/organization`
> endpoint returns the organization bound to the presented organization token.

## List organizations

`GET /api/v1/organizations`

```bash
curl https://api.dotenv.cloud/api/v1/organizations \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/json"
```

## Create an organization

`POST /api/v1/organizations`

```bash
curl -X POST https://api.dotenv.cloud/api/v1/organizations \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Acme Corporation" }'
```

Returns `201 Created` with the new organization in `data`.

## Get an organization

`GET /api/v1/organizations/{organization}` — requires `organization:read`.

```bash
curl https://api.dotenv.cloud/api/v1/organizations/01ARZ3NDEKTSV4RRFFQ69G5FAV \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/json"
```

Example response:

```json
{
  "data": {
    "type": "organizations",
    "id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
    "attributes": {
      "name": "Acme Corporation",
      "plan_name": "free",
      "status": "active",
      "created_at": "2024-01-01T00:00:00+00:00",
      "updated_at": "2024-01-01T00:00:00+00:00"
    },
    "relationships": {
      "owner": { "data": { "type": "users", "id": "42" } },
      "teams": { "data": [{ "type": "teams", "id": "engineering" }] }
    }
  }
}
```

Teams are identified by their team code.

## Get the current organization

`GET /api/v1/organization` returns the organization associated with the current organization API
token, in the same format as `GET /api/v1/organizations/{organization}`. It needs an organization
token: a user token gets `404 organization_not_found`, so list a user's organizations with
`GET /api/v1/organizations` instead. Each call is rate-limited and counts as an API call against the
organization's monthly allowance.

```bash
curl https://api.dotenv.cloud/api/v1/organization \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/json"
```

## Update an organization

`PUT` or `PATCH /api/v1/organizations/{organization}` — requires `organization:update`.

```bash
curl -X PATCH https://api.dotenv.cloud/api/v1/organizations/01ARZ3NDEKTSV4RRFFQ69G5FAV \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Acme Corp (renamed)" }'
```

## Delete an organization

`DELETE /api/v1/organizations/{organization}` — requires `organization:delete`. Returns `204 No Content`.

```bash
curl -X DELETE https://api.dotenv.cloud/api/v1/organizations/01ARZ3NDEKTSV4RRFFQ69G5FAV \
  -H "Authorization: Bearer <token>"
```

## Members

Members are invited and managed from the dashboard (**Organization → Members**). There is no API
endpoint for adding members.
