Welcome to the JVM-Authorization-Tool wiki!
This wiki is a work in progress but I will add stuff soon
The stuff below is just there as a placeholder for what will in the future be coverred by this wiki

## How to set it up (frontend)

Currently the frontend is only set up for my example, please do not use this but use your own.
My frontend is visible at https://jvm-authorization-tool.vercel.app/ and the back end at https://auth.jvm.hackclub.app/ (it does not have an index)

* __base_url/api/registry/__ 
  * allows you to get all registries or post a new one (if authorized in the .env)
* __base_url/api/registry/__*db_id*__/__ 
  * allows you to get a specific registry by id
* __base_url/api/registry/authenticate/__*db_id*__/__*token*__/__ 
  * allows you to authenticate a new origin for a registry via a generated token (use get request)
* __base_url/api/registry/authenticate/__*db_id*__/create/__ 
  * allows you to create a new token for use with the previous point (use get request; need to be authorized to do so; have post level auth for that database)
* __base_url/api/__*db_id*__/users/__ 
  * allows you to get all users (if authorized in the .env or database) or post a new one (if authorized in the database)
* __base_url/api/__*db_id*__/users/__*id_method*__/__*identifier*__/__ 
  * allows you to get a specific user by either id (id_method=id), username (id_method=username) or email (id_method=email)
* __base_url/api/__*db_id*__/users/authenticate/__*int:time_extension*__/__*token*__/__ 
  * allows you to authenticate a user with a token (token gets refreshed upon doing so), this needs to be done with a post request
* __base_url/api/__*db_id*__/users/authenticate/__*int:time_extension*__/0/__ 
  * allows you to authenticate a user with username and password (token is generated upon succesfull log in), this needs to be done with a post request
