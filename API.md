Here you will find all API endpoints and requirements.

#### Requirements
The text has some information in the URL, anything between <brackets> is a variable that has to be given. What the variables depict is written below the CRUD operations. Besides this there are some general and specific requirements. <br/>

In general your `auth token` has to be sent with to verify you and see if your permissions are sufficient. This has to be given in the request headers as `X-Auth-Token`. The only `exception` to this rule is if you are creating a token at the `UserAuthenticateResource` (`<method>` has to be `create` or `login` for this requirement to be excepted) <br/>

In addition, any request to the `Registry` endpoints require the `db_id` to be given through the headers as well to be able to verify your auth token. It has to be given in the `headers` as `db-id` <br/>

The `RegistryAuthenticateResource` endpoint uses a token to add an `allowed origin`, this token has to be given through the `headers` as well as `AO-Addition-Token` <br/><br/>

#### RegistryListResource
This endpoint is at `/api/registry/` and includes <br/>
**get**: Used to get all registry entries <br/>
**post**: Used to post a new registry entry

#### RegistryLookupResource
This endpoint is at `/api/registry/<db_id>/` and includes <br/>
**get**: Used to get a particular registry entry <br/>
**patch**: Used to patch a registry entry <br/>
\<db_id> is the uid of the db to query

#### RegistryAuthenticateResource
This endpoint is at `/api/registry/authenticate/<db_id>/<method>/` and includes <br/>
**get**: Used to create a token for adding origins or adding an origin, as a get to avoid CORS <br/>
\<db_id> is the uid of the db to query <br/>
\<method> is the method to perform. Either `create` (creating a token) or `add` (adding an allowed origin).

#### UserListResource
This endpoint is at `/api/<db_id>/users/` and includes <br/>
**get**: Used to get all users <br/>
**post**: Used to post a new user <br/>
\<db_id> is the uid of the db to query

#### UserLookupResource
This endpoint is at `/api/<db_id>/users/<id_method>/<identifier>/` and includes <br/>
**get**: Used to get a particular user <br/>
**patch**: Used to patch an user <br/>
**delete**: Used to delete a particular user <br/>
\<db_id> is the uid of the db to query <br/>
\<id_method> is the method to identify the user with. Either `username`, `email`, `id` or `auth_token`. <br/>
\<identifier> the identifier to identify the user with, conform with the id_method

#### UserAuthenticateResource
This endpoint is at `/api/<db_id>/users/authenticate/<method>/<int:time_extension>/` and includes <br/>
**post**: Used to create, extend or revoke a token from an user. <br/>
\<db_id> is the uid of the db to query <br/>
\<method> is the action to perform. Either (`create` or `login`), (`current` or `curr`), (`extend` or `ext`), (`refresh` or `ref`) or (`revoke` or `rev`).