# API

Here you will find all API endpoints and requirements.

---

## Requirements

### Variables in URLs
Anything between `<brackets>` in the URL is a variable that has to be given.  
What the variables depict is written below the CRUD operations.

### Request headers

| Header | When required | Meaning |
|---|---|---|
| `X-Auth-Token` | Most requests | Verifies you and checks if your permissions are sufficient |
| `db-id` | Any request to **Registry** endpoints | Required to verify your auth token in the correct db context |
| `AO-Addition-Token` | RegistryAuthenticateResource | Token used to create/perform allowed origin actions |

**Exception:** you do **not** have to send `X-Auth-Token` when creating a token at `UserAuthenticateResource` (only when `<method>` is `create` or `login`).

---

## Endpoints (overview)

### Registry

| Resource | Endpoint | Methods |
|---|---|---|
| RegistryListResource | `/api/registry/` | `GET`, `POST` |
| RegistryLookupResource | `/api/registry/<db_id>/` | `GET`, `PATCH` |
| RegistryAuthenticateResource | `/api/registry/authenticate/<db_id>/<method>/` | `GET` |

### Users

| Resource | Endpoint | Methods |
|---|---|---|
| UserListResource | `/api/<db_id>/users/` | `GET`, `POST` |
| UserLookupResource | `/api/<db_id>/users/<id_method>/<identifier>/` | `GET`, `PATCH`, `DELETE` |
| UserAuthenticateResource | `/api/<db_id>/users/authenticate/<method>/<int:time_extension>/` | `POST` |

---

## RegistryListResource

**Endpoint:** `/api/registry/`  
**Methods:** `GET`, `POST`

### GET
Used to get all registry entries.

### POST
Used to post a new registry entry.

---

## RegistryLookupResource

**Endpoint:** `/api/registry/<db_id>/`  
**Methods:** `GET`, `PATCH`

**Variables**
- `<db_id>`: the uid of the db to query.

### GET
Used to get a particular registry entry.

### PATCH
Used to patch a registry entry.

---

## RegistryAuthenticateResource

**Endpoint:** `/api/registry/authenticate/<db_id>/<method>/`  
**Methods:** `GET` (used as GET to avoid CORS)

**Headers**
- `db-id`: required
- `AO-Addition-Token`: required

**Variables**
- `<db_id>`: the uid of the db to query.
- `<method>`: the method to perform. Either:
  - `create` (creating a token)
  - `add` (adding an allowed origin)

### GET
Used to create a token for adding origins or to add an origin.

---

## UserListResource

**Endpoint:** `/api/<db_id>/users/`  
**Methods:** `GET`, `POST`

**Variables**
- `<db_id>`: the uid of the db to query.

### GET
Used to get all users.

### POST
Used to post a new user.

---

## UserLookupResource

**Endpoint:** `/api/<db_id>/users/<id_method>/<identifier>/`  
**Methods:** `GET`, `PATCH`, `DELETE`

**Variables**
- `<db_id>`: the uid of the db to query.
- `<id_method>`: the method to identify the user with. Either `username`, `email`, `id` or `auth_token`.
- `<identifier>`: the identifier to identify the user with, conform with the id_method.

### GET
Used to get a particular user.

### PATCH
Used to patch a user.

### DELETE
Used to delete a particular user.

---

## UserAuthenticateResource

**Endpoint:** `/api/<db_id>/users/authenticate/<method>/<int:time_extension>/`  
**Methods:** `POST`

**Variables**
- `<db_id>`: the uid of the db to query.
- `<method>`: the action to perform. Either:
  - (`create` or `login`)
  - (`current` or `curr`)
  - (`extend` or `ext`)
  - (`refresh` or `ref`)
  - (`revoke` or `rev`)
- `<int:time_extension>`: the amount of minutes used when extending a token (depends on method).

### POST
Used to create, extend, refresh or revoke a token from a user.