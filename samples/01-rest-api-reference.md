# User Authentication and Token API Reference

The Authentication and Token API allows client applications to authenticate users, issue JSON Web Tokens (JWT), refresh active sessions, and revoke compromised tokens.

* **Base URL:** `https://example-identity.com`
* **Protocol:** HTTPS only
* **Content Type:** `application/json`

---

## Authentication

All protected endpoints require a valid Bearer token in the `Authorization` HTTP header.

```http
Authorization: Bearer <access_token>
```

---

## Endpoints Summary

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/token` | Authenticate user credentials and issue access and refresh tokens |
| `POST` | `/auth/token/refresh` | Exchange a valid refresh token for a new access token |
| `POST` | `/auth/token/revoke` | Invalidate an active access or refresh token |

---

## 1. Issue Access Token

Authenticates a user with email and password credentials and returns a short-lived JWT access token along with a long-lived refresh token.

### Request

```http
POST /v2/auth/token HTTP/1.1
Host: https://example-identity.com
Content-Type: application/json
```

#### Body Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `email` | string | Yes | Registered user email address |
| `password` | string | Yes | User password (minimum 12 characters) |
| `scope` | string | No | Space-delimited list of requested permissions (defaults to `openid profile`) |

#### Example Request

```bash
curl -X POST https://example-identity.com \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alex.rivera@example.com",
    "password": "CorrectHorseBatteryStaple99!",
    "scope": "openid profile api:read"
  }'
```

### Response

#### Success (`200 OK`)

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "rt_89a7f6c5e4d3b2a10987654321fedcba",
  "scope": "openid profile api:read"
}
```

#### Response Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `access_token` | string | Signed JWT used to authorize API requests |
| `token_type` | string | Token scheme (always `Bearer`) |
| `expires_in` | integer | Access token lifetime in seconds |
| `refresh_token` | string | Single-use token used to obtain a new access token |
| `scope` | string | Granted permission scopes |

---

## 2. Refresh Access Token

Issues a new access token and rotates the refresh token without requiring the user to re-enter credentials.

### Request

```http
POST /v2/auth/token/refresh HTTP/1.1
Host: https://example-identity.com
Content-Type: application/json
```

#### Body Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `refresh_token` | string | Yes | Active refresh token returned from `/auth/token` |

#### Example Request

```bash
curl -X POST https://example-identity.com \
  -H "Content-Type: application/json" \
  -d '{
    "refresh_token": "rt_89a7f6c5e4d3b2a10987654321fedcba"
  }'
```

### Response (`200 OK`)

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.new...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "rt_11223344556677889900aabbccddeeff",
  "scope": "openid profile api:read"
}
```

---

## 3. Revoke Token

Immediately invalidates an active access or refresh token during user sign-out or security remediation.

### Request

```http
POST /v2/auth/token/revoke HTTP/1.1
Host: https://example-identity.com
Authorization: Bearer <access_token>
Content-Type: application/json
```

#### Body Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `token` | string | Yes | The access token or refresh token to revoke |
| `token_type_hint` | string | No | Either `access_token` or `refresh_token` |

### Response (`204 No Content`)

Returns an empty body with HTTP status `204` upon successful revocation.

---

## Error Codes

| HTTP Status | Error Code | Description | Recommended Action |
| :--- | :--- | :--- | :--- |
| `400 Bad Request` | `invalid_request` | Missing required parameter or malformed JSON payload | Verify request body syntax and required fields |
| `401 Unauthorized` | `invalid_credentials` | Email or password is incorrect, or token is expired | Prompt user to re-authenticate or refresh token |
| `403 Forbidden` | `insufficient_scope` | Token lacks required scope for the requested resource | Request an access token with the required scope |
| `429 Too Many Requests` | `rate_limit_exceeded` | Too many authentication attempts in a short window | Respect the `Retry-After` header before retrying |
