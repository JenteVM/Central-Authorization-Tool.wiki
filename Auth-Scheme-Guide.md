This page explains the JSON format used in `RegistryModel.user_auth_scheme` to validate permissions and hierarchy.

The scheme is evaluated by:
- `services/user_service.validate_actions(...)`
- `services/user_service.unpack_settings(...)`

---

<details>
  <summary><strong>1) What is this scheme?</strong></summary>

Each registry entry stores a `user_auth_scheme` JSON object. This object dictates:
- which auth levels can perform actions
- how allow/ban lists work
- how hierarchy rules are applied (when enabled)
- how string-based auth levels can be translated to integers (when `notation` is `string`)

</details>

<details>
  <summary><strong>2) Notation (integer vs string)</strong></summary>

| Key | Allowed values | Meaning |
|---|---|---|
| `notation` | `integer` / `string` | Whether auth levels are numeric or translated strings |

If `notation` is `string`, a `translation_key` must exist to convert string levels to integers during validation.

</details>

<details>
  <summary><strong>3) Translation key (string notation)</strong></summary>

### When do you need translation_key?
You need `translation_key` when you want to store user `auth_level` values as strings (example: `"user"`, `"admin"`, `"superadmin"`) instead of numeric levels.

In that case:
- Set `"notation": "string"`
- Add a `"translation_key"` mapping string auth levels to numeric values

### translation_key format
`translation_key` is a JSON object where:
- keys are string auth levels that users can have in `UserModel.auth_level`
- values are integers (or integer-like strings) used internally for comparisons

Example:

```json
{
  "notation": "string",
  "translation_key": {
    "banned": "0",
    "user": "1",
    "moderator": "3",
    "admin": "5",
    "superadmin": "10"
  },
  "except": [],
  "else": {
    "except": [],
    "allow_key": {
      "else": {
        "bigger_than": null,
        "smaller_than": null,
        "allow": ["admin"],
        "ban": ["banned"]
      }
    },
    "hierarchy": {
      "main": "bigger_than",
      "except": []
    }
  }
}
```

Notes:
- Users can store `auth_level="admin"` (string), and the tool will translate it to `5` internally.
- The allow/ban lists in the scheme can be written in the same notation (string notation), and will also be translated.

### Common mistakes
- Missing `translation_key` while `notation` is `string`.
- Having a user auth level string that is not present in `translation_key`.
- Mixing integer and string notation in the same scheme.

</details>

<details>
  <summary><strong>4) Core rule fields (allow/ban/bounds)</strong></summary>

These fields appear in location blocks (returned by `unpack_settings(...)`):

| Field | Type | Meaning |
|---|---|---|
| `bigger_than` | int \| string \| null | allow if `user > bigger_than` |
| `smaller_than` | int \| string \| null | allow if `user < smaller_than` |
| `allow` | list[int] \| list[string] \| null | explicit allow-list |
| `ban` | list[int] \| list[string] \| null | explicit deny-list |

Notes:
- If a value is `null`, it is treated as “not used”.
- `allow` / `ban` can be `null` or `[]`.
- In `string` notation, values are translated using `translation_key`.

</details>

<details>
  <summary><strong>5) Fallback resolution (primary → fallback → else)</strong></summary>

When validating a permission, the code attempts to resolve keys in this order.

### Application keys
1. `primary_application` (example: `central_authorization_tool`)
2. `fallback_application` (example: `central_application`)
3. `else` (default application rules)

### Location keys
1. `primary_location`
2. `fallback_location`
3. `else`

If required keys are missing and no `else` exists at that level, validation aborts with a server/config error.

</details>

<details>
  <summary><strong>6) Exceptions (except)</strong></summary>

`except` can appear at multiple levels. If a user’s auth level is in `except`, the action is allowed even if other checks would deny it.

Where exceptions can exist:
- registry root
- per-application
- hierarchy blocks

</details>

<details>
  <summary><strong>7) Hierarchy (optional)</strong></summary>

Hierarchy is only evaluated when `validate_actions(..., use_hierarchy=True, ...)` is used.

### hierarchy.main
Supported values (as implemented):
- `bigger_than`
- `smaller_than`
- `advanced`

### Advanced hierarchy
In `advanced`, the scheme can define rules that depend on the acting user’s own auth level (`self`) and/or the target user’s auth level.

The code supports `self` expressions like:
- `self`
- `self+1`
- `self-2`

</details>

<details>
  <summary><strong>8) Scheme structure (inline / layered view)</strong></summary>

This section shows how the scheme is layered, from the outermost keys down to a specific location.

### 1) The raw JSON (minimal integer template)
```json
{
  "notation": "integer",
  "except": [],
  "else": {
    "except": [],
    "allow_key": {
      "else": {
        "bigger_than": "4",
        "smaller_than": null,
        "allow": [],
        "ban": []
      }
    },
    "hierarchy": {
      "main": "bigger_than",
      "except": []
    }
  }
}
```

### 2) Layer pointers (what each block represents)
```text
{
  "notation": "integer",
  "except": [],
  ^^^^^^^^ registry-level exceptions (applies everywhere)

  "else": {
  ^^^^^^^ default application block (used when a specific application key is missing)

    "except": [],
    ^^^^^^^ application-level exceptions (applies within this application only)

    "allow_key": {
      "else": {
      ^^^^^^ default location rules (used when a specific location key is missing)

        "bigger_than": "4",
        "smaller_than": null,
        "allow": [],
        "ban": []
      }
    },

    "hierarchy": {
    ^^^^^^^^^ optional hierarchy configuration (only used when validate_actions(..., use_hierarchy=True))

      "main": "bigger_than",
      "except": []
    }
  }
}
```

### How to read the layers (practical meaning)
- **Registry-level (`except`)**: overrides everything.
- **Application block**: chosen by `primary_application → fallback_application → else`.
- **Application-level (`except`)**: overrides rules within that chosen application.
- **Location block**: chosen by `primary_location → fallback_location → else`.
- **Location rule fields** determine whether an action is allowed.
- **Hierarchy block** is only relevant when a call uses hierarchy mode.

</details>

<details>
  <summary><strong>9) Translation scheme (migration / renaming guide)</strong></summary>

This section explains the `translation` mapping used when patching a registry entry (for example in `patch_registry_entry(..., translation=...)`).

### Important: translation scheme ≠ translation_key
These are different:

#### 1) translation_key (inside the auth scheme)
Used only when `notation` is `string`.  
It maps **name → integer** so the backend can compare levels numerically.

Example:
```json
{
  "banned": "0",
  "user": "1",
  "moderator": "3",
  "admin": "5",
  "superadmin": "10"
}
```

#### 2) translation (translation scheme, used during patching)
Used when you change how auth levels are stored and you need to update existing users.  
It maps **old stored auth_level → new stored auth_level**.

Example (renaming strings):
```json
{
  "admin": "administrator",
  "superadmin": "root"
}
```

Example (integer → string migration):
```json
{
  "0": "banned",
  "1": "user",
  "3": "moderator",
  "5": "admin",
  "10": "superadmin"
}
```

### When should you use a translation scheme?
Use it when:
- you rename string auth levels (example: `"admin"` → `"administrator"`)
- you switch from integer auth levels to string auth levels
- you switch from string auth levels to integer auth levels (less common)

If you are not changing stored user auth levels, you do not need translation.

### What the backend does with translation
When `translation` is provided during a registry patch:
- the backend iterates all users in the user database
- for each user, it tries to replace their current auth level:
  - `user.auth_level = translation[str(user.auth_level)]`
  - if the user’s value is not found in the mapping, it is left unchanged

So: translation only changes values that you explicitly map.

### Recommended “what to do” steps (safe workflow)

#### Case A — You are only renaming string levels
1. Update your **auth scheme**:
   - keep `notation: "string"`
   - update `translation_key` to include the new names
2. Create a **translation scheme**:
```json
{
  "admin": "administrator"
}
```
3. Patch the registry entry with:
   - `auth_scheme` = updated auth scheme JSON
   - `translation` = mapping above
4. Verify:
   - check some users and confirm permissions still work

#### Case B — You are migrating integer → string
1. Decide your final naming + numeric meaning (build `translation_key` first).
2. Update the auth scheme:
   - set `notation: "string"`
   - add `translation_key`
3. Create a translation scheme converting old integers to new names:
```json
{
  "0": "banned",
  "1": "user",
  "3": "moderator",
  "5": "admin",
  "10": "superadmin"
}
```
4. Patch the registry entry with both `auth_scheme` and `translation`.
5. Verify users now store string auth levels and you did not softlock.

### Common mistakes
- Updating `notation` to `"string"` but forgetting `translation_key`.
- Mapping to names that do not exist in `translation_key`.
- Only partially mapping old levels (unmapped levels stay unchanged).

</details>

<details>
  <summary><strong>10) Everything put together (practical steps)</strong></summary>

This section is meant to be a "do this" walkthrough.

### Step 1: choose how you store auth levels
Pick one:
- **Integer auth levels**: users store `auth_level` like `1`, `5`, `10`
- **String auth levels**: users store `auth_level` like `"user"`, `"admin"`, `"superadmin"` and you provide `translation_key`

### Step 2: define global defaults
At the top level of the scheme, always define:
- `notation`
- `except` (use `[]` if you don’t need exceptions)
- an `else` block (default application rules)

### Step 3: define application rules
Inside your application block (or `else` fallback), define:
- `allow_key`: permission rules for each location (endpoint/action)
- (optional) `hierarchy`: rules for acting on other users

### Step 4: add locations you actually check in code
For each action you validate in `validate_actions(...)`, add that location key under `allow_key`.  
Remember: `primary_location → fallback_location → else`.

### Step 5: test with real users
- Create at least one admin-level user.
- Verify admin can still perform critical actions after changes.

### Step 6: avoid softlocks
Some operations will be prevented if they would result in no remaining user with critical permissions.

</details>

<details>
  <summary><strong>11) Examples (pick one)</strong></summary>

This section contains complete example schemes you can copy/paste and modify.

<details>
  <summary><strong>Example A — Minimal integer scheme (admin-only default)</strong></summary>

```json
{
  "notation": "integer",
  "except": [],
  "else": {
    "except": [],
    "allow_key": {
      "else": {
        "bigger_than": "4",
        "smaller_than": null,
        "allow": [],
        "ban": []
      }
    },
    "hierarchy": {
      "main": "bigger_than",
      "except": []
    }
  }
}
```

**Inline explanation**
- `bigger_than="4"` allows `5+` by default.

</details>

<details>
  <summary><strong>Example B — “Admin and above” (safe pattern)</strong></summary>

```json
{
  "notation": "integer",
  "except": [],
  "else": {
    "except": [],
    "allow_key": {
      "else": {
        "bigger_than": "5",
        "smaller_than": null,
        "allow": ["5"],
        "ban": []
      }
    },
    "hierarchy": {
      "main": "bigger_than",
      "except": []
    }
  }
}
```

**Inline explanation**
- `allow: ["5"]` includes admin.
- `bigger_than: "5"` includes levels above admin too.

</details>

<details>
  <summary><strong>Example C — String notation + translation_key</strong></summary>

```json
{
  "notation": "string",
  "translation_key": {
    "banned": "0",
    "user": "1",
    "admin": "5",
    "superadmin": "10"
  },
  "except": [],
  "else": {
    "except": [],
    "allow_key": {
      "else": {
        "bigger_than": "admin",
        "smaller_than": null,
        "allow": ["admin"],
        "ban": ["banned"]
      }
    },
    "hierarchy": {
      "main": "bigger_than",
      "except": []
    }
  }
}
```

**Inline explanation**
- Stores user auth levels as strings but compares them numerically using `translation_key`.

</details>

<details>
  <summary><strong>Example D — Per-location rules (override a single action)</strong></summary>

```json
{
  "notation": "integer",
  "except": [],
  "else": {
    "except": [],
    "allow_key": {
      "registry_patch_user_auth_scheme": {
        "bigger_than": null,
        "smaller_than": null,
        "allow": ["10"],
        "ban": []
      },
      "else": {
        "bigger_than": "5",
        "smaller_than": null,
        "allow": ["5"],
        "ban": []
      }
    },
    "hierarchy": {
      "main": "bigger_than",
      "except": []
    }
  }
}
```

</details>

</details>

<details>
  <summary><strong>12) Troubleshooting</strong></summary>

<details>
  <summary><strong>“Invalid settings” / abort(500) errors</strong></summary>

Usually means the scheme is missing required keys and does not provide an `else` fallback at the expected level.

Suggested checks:
- Does the application key exist or is there an `else` at the registry root?
- Does `allow_key` include your location or an `else` fallback?
- If `notation` is `string`, is `translation_key` present and complete?

</details>

<details>
  <summary><strong>Auth levels stored as strings</strong></summary>

If `notation` is `string`, make sure:
- user `auth_level` values match keys in `translation_key`
- the resulting translation values are valid integers
- your scheme values (allow/ban/bounds) are consistent with string notation

</details>

</details>