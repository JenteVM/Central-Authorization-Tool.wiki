# Auth Scheme Guide

This page explains the JSON format used in `RegistryModel.user_auth_scheme` to validate permissions and hierarchy.

---

## What is it?
Each registry entry stores a `user_auth_scheme` JSON object. This object dictates:
- which auth levels can perform actions
- how allow/ban lists work
- how hierarchy rules are applied (when enabled)

The scheme is evaluated by:
- `services/user_service.validate_actions(...)`
- `services/user_service.unpack_settings(...)`

---

## Notation

| Key | Allowed values | Meaning |
|---|---|---|
| `notation` | `integer` / `string` | Whether auth levels are numeric or translated strings |

If `notation` is `string`, a `translation_key` must exist to convert string levels to integers during validation.

---

## Core rule fields
These fields appear in location blocks (returned by `unpack_settings(...)`):

| Field | Type | Meaning |
|---|---|---|
| `bigger_than` | int \| null | allow if `user > bigger_than` |
| `smaller_than` | int \| null | allow if `user < smaller_than` |
| `allow` | list[int] \| null | explicit allow-list |
| `ban` | list[int] \| null | explicit deny-list |

Notes:
- If a value is `null`, it is treated as “not used”.
- `allow` / `ban` can be `null` or `[]`.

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

## Hierarchy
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

</details>