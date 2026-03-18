Here the Registry- and UserModel are denoted, these are the way data is stored in the db.

#### RegistryModel
The RegistryModel is what defines the location and handling of user databases. It contains the following fields: <br/>
**db_id**: This field contains the public uid of any database entry. This is what is used to identify the db to act on. <br/>
**db_secret**: This field contains the private uid of any database entry. This is what is used on the backend to connect to the database. <br/>
**app_name**: This field is what is used to identify applications as an administrator or debugger. <br/>
**allowed_origins**: This field contains all allowed origins seperated by a comma. (origins do not contain trailing slashes) <br/>
**AO_addition_token**: This field contains a token that can be used to add an allowed origin <br/>
**user_auth_scheme**: This field contains a json object dictating how hierarchy and other permissions are to be handled. See [auth scheme guide](https://github.com/JenteVM/Central-Authorization-Tool/wiki/auth_scheme_guide/) for details. <br/>
**authorized**: This field is unused but was meant to be a way for administrators to unauthorize applications breaking ToS or for any other reason. <br/>

#### UserModel
The UserModel is how users are saved in a user database. It contains the following fields: <br/>
**user_id**: This field contains the uid of any user. Primary way to identify users on the backend. <br/>
**username**: This field contains the username of any user (has to be unique). Can be used to identify an user (depends on the endpoint) <br/>
**email**: This field contains the email of any user (has to be unique). Can be omitted or used to identify an user (depends on the endpoint) <br/>
**password_hash**: This field contains the hashed password of an user. <br/>
**show_email**: This field contains a boolean telling the backend whether to display the users email or not. <br/>
**auth_level**: This field contains the auth level of an user. Used together with the databases user_auth_scheme to check permissions. <br/>
**auth_token**: This field contains the current auth_token of an user. Can be used to identify an user. (required to be sent in the headers of any request for authentication) <br/>
**auth_token_expiration**: This field contains a date time telling the backend when the auth token expires. <br/>
**creation_date**: This field contains a date time from when the user was created. (does not have any other purpose at this time, may get flagging purposes)