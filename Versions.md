Here you will find all versions and what was included in that version.

---
## V1
Version 1 is the release of this application. It should now be stable enough for use.

#### V1.0
Version 1.0 features the version bump.

**changes**
1. Version bump
2. clarified the Readme.md and Security.md
3. clarified 1 error code

## V0
Version 0 is the beta version, with this application not yet being stable (following SemVer versioning).

### V0.4
Version 0.4 is the version in which documentation was added along with some patches.

**Changes**
1. Hierarchy was not yet implemented for the user `DELETE` endpoint, so it was added in this update.
2. Superadmins were not yet implemented, so I implemented that logic as well, superadmins being admins that work across applications and/or locations.

### V0.3
Version 0.3 is the version which implemented hierarchy. In this version every location checks for permissions for that location from the user trying to access said location.

**Changes**
- Added: Hierarchy validation for actions (location-based permission checks).

### V0.2
Version 0.2 is the version which implemented auth token requirements. Every location requires an auth token to be sent with that is able to identify the user trying to access that particular endpoint.

**Changes**
- Added: `X-Auth-Token` requirement for authenticated endpoints.

### V0.1
Version 0.1 is the version which implemented SemVer versioning.

**Changes**
- Added: SemVer versioning scheme for releases.

#### V0.1
Version 0.1 is the version which implemented SemVer versioning.
