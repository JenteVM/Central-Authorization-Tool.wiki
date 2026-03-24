# Backend Setup & Startup Guide (Central Authorization Tool)

This document explains how to **set up**, **start**, and **keep running** the Central Authorization Tool backend, including common debugging steps for local development and hosting.

Repository:
- `JenteVM/Central-Authorization-Tool`

---

<details>
  <summary><strong>1) Prerequisites</strong></summary>

- Git
- Python 3.10+ (recommended)
- `pip`
- Optional but recommended: `python -m venv` (virtual environment)

</details>

---

<details>
  <summary><strong>2) Clone and enter the repo</strong></summary>

```bash
git clone https://github.com/JenteVM/Central-Authorization-Tool.git
cd Central-Authorization-Tool
```

</details>

---

<details>
  <summary><strong>3) Create and activate a virtual environment</strong></summary>

### Windows (PowerShell)
```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Linux/macOS
```bash
python3 -m venv .venv
source .venv/bin/activate
```

</details>

---

<details>
  <summary><strong>4) Install dependencies</strong></summary>

```bash
pip install -r requirements.txt
```

If dependency installation fails:
- upgrade pip:
  ```bash
  python -m pip install --upgrade pip
  ```
- then retry `pip install -r requirements.txt`

</details>

---

<details>
  <summary><strong>5) Create .env (all values are required)</strong></summary>

The backend requires a `.env` file. Everything from `.env.example` must be set.

### Create the file
```bash
cp .env.example .env
```

(Windows without `cp`: copy `.env.example` to `.env` manually.)

### .env.example (reference)
```dotenv
API_LOCATION=location # (example: 0.0.0.0)
API_PORT=port_number # (example: 5000)
ALLOWED_REGISTRY_CREATORS=location,location,etc. # (example: https://google.com,https://safari.com)
DB_REGISTRY=registry_database_name # (example: Registry.db)

USERNAME=username # (example: JVM)
EMAIL=email # (example: JVM@location.place)
PASSWORD=password # (example: Password123)

DEFAULT_USER_AUTH_LEVEL=default_user_auth_level # (example: 1) This is the default auth level assigned to newly created users if no specific auth level is provided during user creation. It can be overridden by providing a specific auth level when creating a user.
DEFAULT_AUTH_LEVEL=default_auth_level # (example: 5) This is used for the administrative user
DEFAULT_AUTH_SCHEME=default_auth_scheme_as_string # (example: '{"notation": "integer", "else": {"allow_key": {"else": {"smaller_than": null, "bigger_than": "5", "allow": null, "ban": null}}, "hierarchy": {"main": "advanced", "advanced": {"else": {"else": {"smaller_than": null, "bigger_than": "self+1", "allow": null, "ban": null}}}, "except": null}, "except": null}, "except": ["5"]}')

TESTING=False #changing this to True will disable authentication for testing purposes (like when having switched user/registry models)
```

### Notes on important keys
- `API_LOCATION`
  - local-only: `127.0.0.1`
  - hosted (Docker/Render/VPS): `0.0.0.0`
- `API_PORT`
  - local example: `5000`
  - hosted: must match the platform’s port mapping (some platforms require binding to a provided port)
- `ALLOWED_REGISTRY_CREATORS`
  - comma-separated list of origins that are allowed to perform certain registry bootstrap actions
  - use full origins (scheme + host + optional port), no trailing slash
- `DEFAULT_AUTH_SCHEME`
  - must be a valid JSON string (quoted) representing the default auth scheme

</details>

---

<details>
  <summary><strong>6) Start the backend</strong></summary>

From the repository root:

```bash
python main.py
```

Expected behavior on first start:
- the backend creates required runtime files/folders (for example the registry database file defined by `DB_REGISTRY`)
- the backend bootstraps required defaults based on `.env` values

</details>

---

<details>
  <summary><strong>7) Verify it is running</strong></summary>

### Local verification
If `API_LOCATION=127.0.0.1` and `API_PORT=5000`:

```bash
curl http://127.0.0.1:5000/
```

or try opening the API endpoints you expect to exist.

### Common “it started but I can’t reach it” causes
- binding to `127.0.0.1` while trying to access from another device/container
- wrong port
- firewall/security group rules

</details>

---

<details>
  <summary><strong>8) Keeping it running (development vs production)</strong></summary>

### Development (simple)
Run:
```bash
python main.py
```
Keep the terminal open.

### Production (recommended patterns)
A process manager is recommended so the backend restarts if it crashes:
- `systemd` (Linux)
- `supervisord`
- Docker restart policies
- Hosting platform “always on” service (Render/Fly/etc.)

What matters operationally:
- stable storage for the registry DB file (and any other generated DBs)
- stable `.env` configuration
- correct bind host/port

</details>

---

<details>
  <summary><strong>9) Hosting / reverse proxy notes (common failure points)</strong></summary>

### Bind address
Hosted deployments usually require:
- `API_LOCATION=0.0.0.0`

If bound to `127.0.0.1`, a reverse proxy/container port mapping may not be able to connect.

### HTTP vs HTTPS origins
Allowed origins are strict:
- `https://example.com` is not the same origin as `http://example.com`
- `https://example.com` is not the same origin as `https://example.com:443` in some setups

Ensure the origin you add matches exactly what the browser sends.

### Proxies and headers
If a reverse proxy terminates TLS, the backend may see HTTP while the browser origin is HTTPS.
Common mitigations:
- proxy pass-through of headers like `X-Forwarded-Proto`
- configure the proxy and backend consistently so generated URLs and security assumptions match

### Rate limiting / 429
If requests return 429 (Too Many Requests):
- slow down automated retries
- ensure the frontend does not spam validation endpoints unnecessarily

</details>

---

<details>
  <summary><strong>10) Debugging checklist</strong></summary>

### Backend does not start
- `.env` missing or incomplete (all `.env.example` keys must be set)
- wrong Python version
- missing dependencies (`pip install -r requirements.txt`)

### “Address already in use”
- change `API_PORT`
- or stop the process that already uses that port

### Frontend gets CORS blocked
- allowed origins cannot be patched
- allowed origins must be added via the special endpoint
- ensure the origin that is being added matches the frontend’s actual origin (scheme/host/port)

### “It works locally but not when hosted”
Most common causes:
- `API_LOCATION` should be `0.0.0.0` on hosts/containers
- wrong exposed port / platform-provided port not used
- missing persistent storage for the DB file(s)
- mismatch between HTTP/HTTPS origin strings

</details>

---

<details>
  <summary><strong>11) TESTING mode</strong></summary>

`.env` includes:

- `TESTING=False`

Setting `TESTING=True` disables authentication for testing purposes (example: after switching user/registry models).

This should not be enabled on public deployments.

</details>