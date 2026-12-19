---
id: conventions
title: Conventions
sidebar_position: 2
---

# Conventions

## Base URLs

Each API lives on its own host, and paths in this reference are relative to that host's base URL.

| API | Base URL |
| --- | --- |
| Main site | `https://haulmp.com/api` |
| Live map | `https://map.haulmp.com` (note: no `/api` prefix on most paths) |
| Accounts | `https://accounts.haulmp.com/api` |
| Company platform | `https://vtc.haulmp.com/api` |
| Forum | `https://forum.haulmp.com/api/forum` |

## Path placeholders

Values in curly braces are filled in by the client, for example `{slug}` or `{c}`. On the company platform, `{c}` is a **company id**.

## Query strings

Query parameters appear after `?` in the endpoint heading (for example `?page=`). Their exact accepted values aren't specified in the source; the parameter tables note what is known.

## Methods

The methods shown are the ones the site code actually sends. A method marked *inferred* in the source is flagged where it appears.

## Authentication

Endpoints are marked **Authentication: none** or **Authentication: signed in** on each page.

Signed-in endpoints use a session cookie plus a CSRF token:

1. Sign in on the site so the browser holds the session cookie. The sign-in calls themselves aren't documented yet.
2. Call `GET /api/session` on the same host with that cookie. The JSON response contains a `csrf` field.
3. Send that value back in an `X-CSRF-Token` header, together with the cookie, on later calls to that host.

```bash
CSRF=$(curl -s https://vtc.haulmp.com/api/session \
  -H "Accept: application/json" \
  -H "Cookie: <session cookie>" | jq -r .csrf)

curl https://vtc.haulmp.com/api/vtc-notifications \
  -H "Accept: application/json" \
  -H "Cookie: <session cookie>" \
  -H "X-CSRF-Token: $CSRF"
```

| Header | When |
| --- | --- |
| `Accept: application/json` | Always |
| `Cookie` | Signed-in endpoints. The cookie name isn't recorded in the source captures. |
| `X-CSRF-Token` | Sent by the web client on most signed-in company platform and forum calls. Not sent on `/billing/due`. |

:::note Observed, not guaranteed
Only `GET` requests were captured. The web client's headers are documented as observed. Whether the server enforces the CSRF header on `GET` is not confirmed; expect it on `POST`, `PUT`, `PATCH` and `DELETE`. Each host issues its own token, so fetch it from the host you are calling.
:::

## Rate limits

Responses from `haulmp.com`, `accounts`, `vtc` and `forum` carry `RateLimit-Policy: "400-in-1min"`, which is 400 requests per 60 seconds, plus a `RateLimit` header with the current state. The live map sent no rate-limit headers.

## Cross-origin use

`haulmp.com` calls `accounts.haulmp.com/api/session/brief` from the browser with credentials. Responses seen on `haulmp.com` allowed the origin `https://haulmp.com`, so browser apps hosted elsewhere should not expect to call these endpoints directly. Server-side clients are not subject to CORS.
