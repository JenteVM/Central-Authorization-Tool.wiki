# Models

Here the Registry- and UserModel are denoted, these are the way data is stored in the db.

---

## RegistryModel
The RegistryModel is what defines the location and handling of user databases. It contains the following fields:

- **db_id**: This field contains the public uid of any database entry. This is what is used to identify the db to act on.
- **db_secret**: This field contains the private uid of any database entry. This is what is used on the backend to connect to the database.
- **app_name**: This field is what is used to identify applications as an administrator or debugger.
- **allowed_origins**: This field contains all allowed origins seperated by a comma. (origins do not contain trailing slashes)
- **AO_addition_token**: This field contains a token that can be used to add an allowed origin.
- **user_auth_scheme**: This field contains a json object dictating how hierarchy and other permissions are to be handled. See [Auth Scheme Guide](https://github.com/JenteVM/Central-Authorization-Tool/wiki/Auth-Scheme-Guide/) for details.
- **authorized**: This field is unused but was meant to be a way for administrators to unauthorize applications breaking ToS or for any other reason.

---

## UserModel
The UserModel is how users are saved in a user database. It contains the following fields:

- **user_id**: This field contains the uid of any user. Primary way to identify users on the backend.
- **username**: This field contains the username of any user (has to be unique). Can be used to identify a user (depends on the endpoint).
- **email**: This field contains the email of any user (has to be unique). Can be omitted or used to identify a user (depends on the endpoint).
- **password_hash**: This field contains the hashed password of a user.
- **show_email**: This field contains a boolean telling the backend whether to display the users email or not.
- **auth_level**: This field contains the auth level of a user. Used together with the databases user_auth_scheme to check permissions.
- **auth_token**: This field contains the current auth_token of a user. Can be used to identify a user. (required to be sent in the headers of any request for authentication)
- **auth_token_expiration**: This field contains a date time telling the backend when the auth token expires.
- **creation_date**: This field contains a date time from when the user was created. (does not have any other purpose at this time, may get flagging purposes)