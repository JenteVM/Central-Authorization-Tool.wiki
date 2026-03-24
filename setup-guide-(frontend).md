# Frontend Guide (Central Authorization Tool — Centralized Actions Console)

This document explains how to use the **Centralized Actions Console** (static HTML/JS) to manage and test a Central Authorization Tool backend.

The console is intended for:
- authenticating users (getting/refreshing `auth_token`)
- testing user CRUD endpoints
- creating/looking up registries
- updating registry settings where supported
- **adding allowed origins using the special allowed-origin endpoint** (the only supported way)

Source of the console files:
- `https://github.com/JenteVM/Public-Tests/tree/main/Central-Authorization-Tool`

---

<details>
  <summary><strong>1) Folder contents</strong></summary>

Use these files:

- `Central-Authorization-Tool/index.html`  
  The console UI (everything is in one file: HTML + CSS + JavaScript).

- `Central-Authorization-Tool/config.js`  
  Runtime configuration. The console reads `window.APP_CONFIG.apiBase` from this file.

</details>

---

<details>
  <summary><strong>2) Configuration (config.js)</strong></summary>

`config.js` defines the backend base URL:

```js
window.APP_CONFIG = {
  // Base URL for the backend API (must end with a trailing slash)
  apiBase: "http://127.0.0.1:5000/"
};
```

Rules:
- `apiBase` must end with `/`
- examples:
  - `http://127.0.0.1:5000/`
  - `https://central-authorization-tool.onrender.com/`

</details>

---

<details>
  <summary><strong>3) Running the console</strong></summary>

The console is a static site and should be served over HTTP (recommended) instead of opening the file directly.

Example:

```bash
git clone https://github.com/JenteVM/Public-Tests.git
cd Public-Tests/Central-Authorization-Tool
python -m http.server 5173
```

Open:
- `http://localhost:5173/index.html`

</details>

---

<details>
  <summary><strong>4) How the console stores state</strong></summary>

The console uses `localStorage` to persist session information:

- `authToken`  
  Stored after user authentication. Sent as `X-Auth-Token` on protected requests.

- `lastDbId`  
  Stored after authentication and some registry actions. Used as the default database id for subsequent requests.

- `lastValidated` / `userId` / `userRole`  
  Stored for display and token refresh flows.

The request helper `authFetch(url, options)` automatically:
- injects `X-Auth-Token` when `authToken` exists
- injects `db-id` based on:
  - `lastDbId`, or
  - extracting `<db_id>` from registry URLs

</details>

---

<details>
  <summary><strong>5) User authentication (token creation + refresh)</strong></summary>

The console’s “User Authentication” panel performs token creation via:

- `POST {apiBase}api/<db_id>/users/authenticate/create/<time_extension>/`
- body: `{ "username_or_email": "...", "password": "..." }`

On success, it stores:
- `authToken` (from `auth_token`)
- `lastDbId`
- metadata (user id, role, validation timestamp)

Token refresh/validation is performed by:

- `POST {apiBase}api/<db_id>/users/authenticate/curr/<time_extension>/`
- body: `{ "user_id": "<id>" }`
- header: `X-Auth-Token: <existing token>`

The console also includes a “soft auto refresh” loop that periodically calls validation if there is recent user activity.

</details>

---

<details>
  <summary><strong>6) Allowed origins (CORS) — supported mechanism</strong></summary>

Allowed origins:
- cannot be modified via registry PATCH
- must be added using the special registry authentication endpoint

Key rules:
- the **first** allowed origin does **not** require a user login
- the **second/third/...** allowed origin requires:
  - a valid **AO-Addition-Token**
  - **and** a valid **user auth token** (`X-Auth-Token`)

The console uses this request shape:

- `GET {apiBase}api/registry/authenticate/<db_id>/token/`
- header: `AO-Addition-Token: <token>`

For second/third/... origins, the backend also requires:
- header: `X-Auth-Token: <user token>`

**Important behavior**
In most CORS-based systems, the backend reads the browser-sent `Origin` header and adds/validates the origin that the request came from.

That implies:
- to allow `http://localhost:5173`, the console must be accessed from `http://localhost:5173` when calling the add-origin endpoint.

</details>

---

<details>
  <summary><strong>7) Allowed origins — premade “1 command” snippets</strong></summary>

These snippets can be pasted into the browser DevTools console while the console page is open.

They are intentionally minimal: fill variables, run once.

### A) First allowed origin (no user token required)
```js
/**
 * Adds the current browser Origin as the first allowed origin for a registry.
 *
 * Requirements:
 * - The backend allows the first origin to be added without X-Auth-Token.
 * - A valid FIRST_AO_TOKEN must exist (if required by backend).
 * - The console must be served from the origin that should be added.
 */
async function addFirstAllowedOrigin({ DB_ID, FIRST_AO_TOKEN }) {
  if (!DB_ID) throw new Error("DB_ID is required");
  if (!FIRST_AO_TOKEN) throw new Error("FIRST_AO_TOKEN is required");

  const apiBase = (window.APP_CONFIG && window.APP_CONFIG.apiBase) || "";
  if (!apiBase) throw new Error("Missing APP_CONFIG.apiBase");
  if (!apiBase.endsWith("/")) throw new Error("APP_CONFIG.apiBase must end with '/'");

  const url = `${apiBase}api/registry/authenticate/${encodeURIComponent(DB_ID)}/token/`;
  const res = await fetch(url, {
    method: "GET",
    headers: { "AO-Addition-Token": FIRST_AO_TOKEN }
  });

  const data = await res.json().catch(() => ({}));
  if (!res.ok) throw new Error(`Add first origin failed (${res.status}): ${JSON.stringify(data)}`);
  return data;
}

// Example:
await addFirstAllowedOrigin({
  DB_ID: "FILL_DB_ID",
  FIRST_AO_TOKEN: "FILL_FIRST_TOKEN"
});
```

### B) Next allowed origins (AO token + user auth token required)
```js
/**
 * Adds the current browser Origin as a next allowed origin for a registry.
 *
 * Requirements:
 * - A valid AO token that grants adding an origin.
 * - A valid user token stored in localStorage.authToken (from the console login).
 * - The console must be served from the origin that should be added.
 */
async function addNextAllowedOrigin({ DB_ID, AO_ADDITION_TOKEN }) {
  if (!DB_ID) throw new Error("DB_ID is required");
  if (!AO_ADDITION_TOKEN) throw new Error("AO_ADDITION_TOKEN is required");

  const apiBase = (window.APP_CONFIG && window.APP_CONFIG.apiBase) || "";
  if (!apiBase) throw new Error("Missing APP_CONFIG.apiBase");
  if (!apiBase.endsWith("/")) throw new Error("APP_CONFIG.apiBase must end with '/'");

  const userToken = localStorage.getItem("authToken");
  if (!userToken) throw new Error("Missing user auth token: localStorage.authToken");

  const url = `${apiBase}api/registry/authenticate/${encodeURIComponent(DB_ID)}/token/`;
  const res = await fetch(url, {
    method: "GET",
    headers: {
      "AO-Addition-Token": AO_ADDITION_TOKEN,
      "X-Auth-Token": userToken
    }
  });

  const data = await res.json().catch(() => ({}));
  if (!res.ok) throw new Error(`Add next origin failed (${res.status}): ${JSON.stringify(data)}`);
  return data;
}

// Example:
await addNextAllowedOrigin({
  DB_ID: "FILL_DB_ID",
  AO_ADDITION_TOKEN: "FILL_TOKEN"
});
```

UI equivalent:
- Registry Management → Authenticate Registry
  - Database ID: `<db_id>`
  - Registry Token: `<AO token>`
  - click: Authenticate Registry

Note: for second/third/... origins, the backend also requires `X-Auth-Token`.  
If the “Authenticate Registry” button does not currently send `X-Auth-Token`, add it in `index.html` by using `authFetch(...)` for that request.

</details>

---

<details>
  <summary><strong>8) What an application frontend should do after setup</strong></summary>

After the registry is created and at least one origin is allowed, a typical application frontend should implement:

1. **Configuration**
   - store backend base URL
   - store the application’s `db_id` (registry id)

2. **Authentication**
   - login endpoint returns `auth_token`
   - store and attach `auth_token` as `X-Auth-Token`

3. **Request headers**
   - send `X-Auth-Token` for protected endpoints
   - send `db-id` where required by the API design

4. **Token refresh**
   - refresh/validate token periodically or on demand
   - handle expiry (force re-login when required)

5. **Separation of concerns**
   - regular users should not see registry/origin management
   - origin management should be admin-only and isolated (separate admin tooling)

</details>

---

<details>
  <summary><strong>9) Troubleshooting (common frontend issues)</strong></summary>

### CORS blocked by browser
Cause:
- current origin is not yet allowed

Fix:
- call the special allowed-origin endpoint (section 7)
- ensure the console is served from the exact origin that should be added

### Origin mismatch
`http://localhost:5173` and `http://127.0.0.1:5173` are different origins.

Fix:
- add the origin that the frontend actually runs on

### Unauthorized (401/403)
Cause:
- missing/expired `X-Auth-Token`
- permissions denied by auth scheme

Fix:
- authenticate again
- validate token using the console’s token validation flow
- confirm auth scheme allows the attempted action

</details>