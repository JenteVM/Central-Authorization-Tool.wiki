This page explains the JSON format used in `RegistryModel.user_auth_scheme` to validate permissions and hierarchy.

The scheme is evaluated by:
- `services/user_service.validate_actions(...)`
- `services/user_service.unpack_settings(...)`

---

## What is it?
Each registry entry stores a `user_auth_scheme` JSON object. This object dictates:
- which auth levels can perform actions
- how allow/ban lists work
- how hierarchy rules are applied (when enabled)
- how string-based auth levels can be translated to integers (when `notation` is `string`)

---

## Notation

| Key | Allowed values | Meaning |
|---|---|---|
| `notation` | `integer` / `string` | Whether auth levels are numeric or translated strings |

If `notation` is `string`, a `translation_key` must exist to convert string levels to integers during validation.

---

## Translation (string notation)

### When do you need translation?
You need translation when you want to store user `auth_level` values as strings (example: `"user"`, `"admin"`, `"superadmin"`) instead of numeric levels.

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
- Your users can now have `auth_level="admin"` (string), and the tool will translate it to `5` internally.
- The allow/ban lists in the scheme can be written in the same notation (string notation), and will also be translated.

### Common mistakes
- Missing `translation_key` while `notation` is `string` (will cause errors).
- Having a user auth level string that is not present in `translation_key`.
- Mixing integer and string notation in the same scheme.

---

## Translation scheme (migration guide)

This section explains how to change an existing database from integer auth levels to string auth levels (or rename existing string levels) without breaking permissions.

### What is a “translation scheme”?
In `services/registry_service.patch_registry_entry(...)` there is an optional `translation` argument.  
This is a JSON mapping that is used to translate existing user auth levels when you update your auth scheme.

In other words:
- `translation` helps migrate existing users to the new auth level values.
- It is applied to each user when patching the registry entry.

### When should you use translation?
Use it when:
- You switch from `notation="integer"` to `notation="string"`.
- You want to rename string levels (example: `"admin"` → `"administrator"`).
- You want to remap levels (example: `5` becomes `"admin"`).

### translation format
`translation` is a JSON object where:
- keys are the *old* auth levels (as strings)
- values are the *new* auth levels (usually strings when using string notation)

Example: switching integer → string:
```json
{
  "0": "banned",
  "1": "user",
  "3": "moderator",
  "5": "admin",
  "10": "superadmin"
}
```

Example: renaming string → string:
```json
{
  "admin": "administrator",
  "superadmin": "root"
}
```

### How to apply it (recommended steps)
1. **Decide the new `translation_key`**
   - Make sure every new string level exists in `translation_key`.
2. **Create a translation mapping**
   - Include all important existing values you use.
3. **Patch the registry entry**
   - Send `auth_scheme` (new scheme JSON) and `translation` (mapping).
4. **Verify**
   - Check a few users and confirm their `auth_level` changed as expected.
   - Confirm permissions still work and softlock prevention did not block the change.

### Important notes
- Keys are treated as strings in JSON, so even integer levels must be written like `"5"`.
- If a user’s auth level is not present in `translation`, it may remain unchanged.
- If the new scheme would cause a softlock (no remaining admin-capable user), the patch may be rejected.

---

## Core rule fields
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

---

## Fallback resolution (primary → fallback → else)
When validating a permission, the code attempts to resolve keys in this order:

### Application keys
1. `primary_application` (example: `central_authorization_tool`)
2. `fallback_application` (example: `central_application`)
3. `else` (default application rules)

### Location keys
1. `primary_location`
2. `fallback_location`
3. `else`

If required keys are missing and no `else` exists at that level, validation aborts with a server/config error.

---

## Exceptions (`except`)
`except` can appear at multiple levels. If a user’s auth level is in `except`, the action is allowed even if other checks would deny it.

Where exceptions can exist:
- registry root
- per-application
- hierarchy blocks

---

## Hierarchy (optional)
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

---

## Scheme structure (inline / layered view)

This section shows how the scheme is layered, from the outermost keys down to a specific location.

### Minimal scheme (shown with layers)

#### 1) The raw JSON (minimal integer template)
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

#### 2) Layer pointers (what each block represents)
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
- **Registry-level (`except`)**: overrides everything. If the user’s auth level is in this list, the action is allowed.
- **Application block**: chosen by `primary_application → fallback_application → else`.
- **Application-level (`except`)**: overrides rules within that chosen application.
- **Location block**: chosen by `primary_location → fallback_location → else`.
- **Location rule fields** (`bigger_than`, `smaller_than`, `allow`, `ban`): determine whether an action is allowed.
- **Hierarchy block**: only relevant when a call uses hierarchy mode (acting on another user / comparing against a target).

---

## Everything put together (practical guide)

This section is meant to be a "do this" walkthrough.

### Step 1: choose how you store auth levels
Pick one:
- **Integer auth levels** (simpler): users store `auth_level` like `1`, `5`, `10`
- **String auth levels** (more readable): users store `auth_level` like `"user"`, `"admin"`, `"superadmin"` and you provide `translation_key`

### Step 2: define global defaults
At the top level of the scheme, always define:
- `notation`
- `except` (use `[]` if you don’t need exceptions)
- an `else` block (default application rules)

### Step 3: define application rules
Inside your application block (or `else` fallback), define:
- `allow_key`: permission rules for each location (endpoint/action)
- (optional) `hierarchy`: rules for acting on other users (patch/delete/etc.)

### Step 4: add locations you actually check in code
In `validate_actions(...)`, your code checks a location using:
- `primary_location`
- `fallback_location`
- `else`

So for each “action” you want to guard, add a matching location key under `allow_key`.

Example locations used by the backend include:
- `registry_patch_user_auth_scheme`
- `registry_patch`
(and any other locations you pass to `validate_actions`)

### Step 5: test with real users
1. Create at least one admin-level user.
2. Verify admin can still perform critical actions after changes.
3. If changing the scheme or auth levels, watch for softlock protection.

### Step 6: avoid softlocks
Some operations will be prevented if they would result in *no remaining user* with critical permissions (softlock prevention).  
If you get blocked, it usually means your scheme does not allow any remaining user to do:
- `registry_patch_user_auth_scheme`

---

## Examples (pick one)

This section contains complete example schemes you can copy/paste and modify.

<details>
  <summary><strong>Example A — Minimal integer scheme (admin-only default)</strong></summary>

Use this if you want “only users above a certain level can do anything unless you override locations”.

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
- `notation=integer`: users store `auth_level` as numbers.
- `bigger_than="4"`: users with level `5+` are allowed by default.
- All locations fall back to this default unless overridden.

</details>

<details>
  <summary><strong>Example B — “Admin and above” (safe pattern)</strong></summary>

Use this when you want to avoid the “strictly greater than” gotcha.  
This explicitly includes admin, and also allows higher levels.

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
- `allow: ["5"]` includes exactly level `5` (admin).
- `bigger_than: "5"` includes anything higher than admin.
- Together: “admin and above”.

</details>

<details>
  <summary><strong>Example C — String notation + translation_key</strong></summary>

Use this if you want readable auth levels like `"user"`, `"admin"`, `"superadmin"`.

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
- Users can store `auth_level="admin"` (string).
- The tool translates it to `5` internally.
- `allow: ["admin"]` includes admin.
- `bigger_than: "admin"` includes superadmin too.
- Together: “admin and above”, plus banning `"banned"`.

</details>

<details>
  <summary><strong>Example D — Per-location rules (override a single action)</strong></summary>

Use this if you want a strict default but allow/deny one specific location explicitly.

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

**Inline explanation**
- Default: “admin and above”.
- But for `registry_patch_user_auth_scheme`: only allow auth level `10`.

</details>

<details>
  <summary><strong>Example E — Using ban to block a specific level</strong></summary>

```json
{
  "notation": "integer",
  "except": [],
  "else": {
    "except": [],
    "allow_key": {
      "else": {
        "bigger_than": "1",
        "smaller_than": null,
        "allow": [],
        "ban": ["3"]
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
- Allows users with auth level `2+` by default.
- But blocks auth level `3` explicitly.

</details>

---

## Troubleshooting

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