Tabbi3 utilises a number of environment variables to function. This page provides an overview of what's needed, what they do, and what's avaialble.

**Required**
* DATABASE_URL
Provides a Postgres connection URI to be used by Sequelize.

* SECRET_TOKEN
A randomly generated sequence of bytes (then converted to hex string) that secures session tokens securely.


**Optional**
* DEVELOPMENT [TRUE/FALSE]
Enables development environment features such as disabling HTTPS enforcement.
