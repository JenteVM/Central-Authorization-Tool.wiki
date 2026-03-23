# Functions

This page denotes all functions and what they do.  
Functions are grouped by file.

---

<details>
  <summary><strong>utils/db_utils.py</strong></summary>

#### get_db_uri
Returns the SQLite URI for the specified database secret.

**Arguments**
- `db_secret` *(string, required)*: database secret used as filename.

**Walkthrough**
1. Builds the `instance/` directory path.
2. Appends the secret to the path.
3. Returns a sqlite URI string ending with `.db`.

**Returns**
- sqlite database URI *(string)*

---

#### generate_ids
Generates a unique database ID and secret for a new database.

**Arguments**
- None.

**Walkthrough**
1. Generates a new `db_id`.
2. Generates a new `db_secret`.

**Returns**
- `(db_id, db_secret)` *(tuple[string, string])*

---

#### generate_AO_addition_token
Generates a token for adding an allowed origin.

**Arguments**
- None.

**Walkthrough**
1. Generates a random hex token.

**Returns**
- AO addition token *(string)*

---

#### generate_user_id
Generates a unique user ID.

**Arguments**
- None.

**Walkthrough**
1. Generates a random hex id.

**Returns**
- user id *(string)*

---

#### generate_auth_token
Generates an authentication token for a user.

**Arguments**
- None.

**Walkthrough**
1. Generates a URL-safe random token.

**Returns**
- auth token *(string)*

---

#### create_user_db
Creates a new database instance for handling user-related operations using `db_secret`.

**Arguments**
- `db_secret` *(string, required)*: used to build the sqlite file location.

**Walkthrough**
1. Builds sqlite URI from `db_secret`.
2. Configures a Flask app with SQLAlchemy for the target database.
3. Runs `db.create_all()`.

**Returns**
- success status *(boolean)*

---

#### connect_with_user_db
Connects to an existing user database using its `db_id`.

**Arguments**
- `db_id` *(string, required)*: the registry database id.

**Walkthrough**
1. Looks up the registry entry by `db_id`.
2. Builds the sqlite URI from the registry entry’s `db_secret`.
3. Creates an app configured for that db and returns `(db, app)`.

**Returns**
- `(db, app)` *(tuple)*, or `(None, None)` if not found.

</details>

---

<details>
  <summary><strong>utils/init_db.py</strong></summary>

#### init_registry_database
Initializes the registry database, base instance, and base instance user.

**Arguments**
- None.

**Walkthrough**
1. Ensures the `instance/` directory exists.
2. Creates the registry database if it does not exist.
3. Creates a default registry entry if no entries exist yet.
4. Creates the corresponding user database.
5. Creates a base user in the user database.

**Returns**
- created `db_id` *(string)*

</details>

---

<details>
  <summary><strong>services/registry_service.py</strong></summary>

#### get_registry_entries
Gets all registry entries from the database.

**Arguments**
- `load_for_return` *(boolean, optional; default: False)*: JSON-load `user_auth_scheme` before returning.

**Walkthrough**
1. Queries all `RegistryModel` entries.
2. Optionally loads `user_auth_scheme` from JSON.

**Returns**
- list of `RegistryModel`

---

#### get_registry_entry_by_id
Gets a specific registry entry.

**Arguments**
- `db_id` *(string, required)*: the database identifier.
- `load_for_return` *(boolean, optional; default: False)*: JSON-load `user_auth_scheme` before returning.

**Walkthrough**
1. Queries the registry entry by `db_id`.
2. Optionally loads `user_auth_scheme`.

**Returns**
- `RegistryModel` or `None`

---

#### create_registry_entry
Creates a new registry entry in the registry database.

**Arguments**
- `app_name` *(string, required)*: the application name.
- `load_for_return` *(boolean, optional; default: False)*: JSON-load scheme before returning.

**Walkthrough**
1. Generates `db_id` and `db_secret`.
2. Inserts the new registry entry.
3. Creates the corresponding user database.

**Returns**
- created `RegistryModel` or `None` if creation failed.

---

#### patch_registry_entry
Updates an existing registry entry.

**Arguments**
- `db_id` *(required)*: the database to update.

Optional:
- `app_name` *(string)*
- `allowed_origins` *(string; comma-separated)*
- `AO_addition_token` *(string)*
- `auth_scheme` *(string; JSON)*
- `translation` *(string or dict; JSON mapping)*
- `authorized` *(boolean)*
- `load_for_return` *(boolean)*

**Walkthrough**
1. Loads the registry entry.
2. Applies field changes.
3. If scheme changes: checks for softlocks and updates users if translation is provided.
4. Commits and returns the updated entry.

**Returns**
- updated `RegistryModel`

---

#### get_reg_token
Retrieves the allowed origins addition token from the request headers.

**Arguments**
- None (request context).

**Walkthrough**
1. Reads `AO-Addition-Token` header.

**Returns**
- token *(string)* or `None`

---

#### get_db_id
Retrieves the database identifier from the request headers.

**Arguments**
- None (request context).

**Walkthrough**
1. Reads `db-id` header.

**Returns**
- db_id *(string)* or `None`

---

#### get_allowed_origins
Retrieves a list of allowed origins for authorized registry entries.

**Arguments**
- `partial` *(boolean, optional; default: False)*: return raw env value instead of list.

**Walkthrough**
1. Queries allowed origins from authorized registry entries.
2. Adds environment allowed registry creators.
3. Returns list (or raw env string if partial).

**Returns**
- list of origins *(list[string])* or raw env value *(string)*

---

#### check_post_level_auth
Checks if the request origin is allowed to perform POST requests.

**Arguments**
- `db_id` *(string, required)*: the registry entry.

**Walkthrough**
1. Reads request `Origin`.
2. Compares against registry entry allowed origins.

**Returns**
- allowed *(boolean)*

---

#### check_get_level_auth
Checks if the request origin is allowed to perform GET requests.

**Arguments**
- `db_id` *(string, required)*: the registry entry.

**Walkthrough**
1. If `TESTING=True`, returns `True`.
2. Otherwise checks request `Origin` against allowed origins.

**Returns**
- allowed *(boolean)*

</details>

---

<details>
  <summary><strong>services/user_service.py</strong></summary>

#### create_user
Creates a new user in the specified database.

**Arguments**
Required:
- `db_id` *(string)*
- `username` *(string)*
- `password` *(string)*

Optional:
- `email` *(string)*
- `auth_level` *(int)*

**Walkthrough**
1. Connects to the user db.
2. Checks if username/email are taken.
3. Hashes password, inserts user and commits.

**Returns**
- `UserModel`

---

#### get_all_users
Retrieves all users from the specified database.

**Arguments**
- `db_id` *(string, required)*

**Walkthrough**
1. Connects to the user db.
2. Returns `UserModel.query.all()`.

**Returns**
- list of `UserModel`

---

#### get_user_by
Retrieves a user by id/username/email/auth_token.

**Arguments**
- `db_id` *(string, required)*
- `id_method` *(string, required)*: `id`, `username`, `email`, `auth_token`
- `identifier` *(string, required)*
- `full_info` *(boolean, optional; default: False)*

**Walkthrough**
1. Connects to the user db.
2. Runs a query depending on method.
3. Optionally returns `[user, app]`.

**Returns**
- `UserModel`, `None`, or `[user, app]`

---

#### update_user
Updates a user’s details in the specified database.

**Arguments**
Required:
- `db_id` *(string)*
- `identifier` *(string; user_id)*

Optional:
- `username` *(string)*
- `email` *(string)*
- `password` *(string)*
- `time_extension` *(int minutes)*
- `curr` *(boolean)*
- `revoke` *(boolean)*
- `refresh` *(boolean)*
- `auth_level` *(int)*
- `forced_scheme` *(string; JSON)*
- `omit_softlock_check` *(boolean)*

**Walkthrough**
1. If changing auth level: checks for softlock (unless omitted).
2. Updates requested fields.
3. Handles token actions (create/extend/refresh/revoke).
4. Commits and returns updated user.

**Returns**
- updated `UserModel`

---

#### delete_user
Deletes a user from the specified database.

**Arguments**
- `db_id` *(string, required)*
- `method` *(string, required)*
- `value` *(string, required)*

**Walkthrough**
1. Loads the target user.
2. Checks softlock.
3. Deletes and commits.

**Returns**
- `{ "message": "User deleted succesfully." }`

---

#### get_auth_token
Retrieves the auth token from request headers.

**Arguments**
- None (request context).

**Walkthrough**
1. Reads `X-Auth-Token` header.

**Returns**
- token *(string)* or `None`

---

#### validate_auth_token
Checks if the provided auth token is valid for the specified database.

**Arguments**
- `db_id` *(string, required)*
- `token` *(string, required)*
- `bypassable` *(boolean, optional; default: True)*

**Walkthrough**
1. If `TESTING=True` and bypassable: returns `True`.
2. Otherwise checks if a user exists with token and unexpired expiration.

**Returns**
- valid *(boolean)*

---

#### softlock_checker
Checks if a softlock will be created.

**Arguments**
- `db_id` *(string, required)*

Optional:
- `user_id` *(string)*
- `new_auth_level` *(int)*
- `forced_scheme` *(string; JSON)*
- `users` *(list[UserModel])*

**Walkthrough**
1. Simulates the change (if applicable).
2. Verifies at least one user still has required permissions.

**Returns**
- softlock would happen *(boolean)*

---

#### validate_actions
Validates if the provided token/user allows actions at the specified location.

**Arguments**
(See function signature; advanced internal validator.)

**Walkthrough**
1. Loads the auth scheme.
2. Resolves application/location keys.
3. Uses `unpack_settings` to compute allow/ban/bounds.
4. Optionally evaluates hierarchy.

**Returns**
- allowed *(boolean)*

---

#### unpack_settings
Unpacks settings for a specific location in the auth scheme.

**Arguments**
(See function signature; internal helper.)

**Walkthrough**
1. Resolves the relevant location key.
2. Converts allow/ban/bounds to normalized numeric values.

**Returns**
- `(bigger_than, smaller_than, allow, ban)` *(tuple)*

</details>