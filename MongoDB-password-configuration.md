MongoDB password configuration in Unfetter requires multiple steps.  Unfetter should be up and running before these steps are taken.

### 1. Add a user to the stix database

In a mongo shell, execute the following command:

```
use stix
db.createUser( { user: "<yourusername>",
pwd: "<yourpassword>",
roles: [ "readWrite"] } )
db.getCollection('stix').find({})
```

### 2. Stop the stack
### 3. Add the username and password to `docker-compose`

- Change all instances of `MONGO_USER=` to `MONGO_USER=<yourusername>`
- Change all instances of `MONGO_PASSWORD=` to `MONGO_PASSWORD=<yourpassword>`

### 4. Enable the `--auth` flag for MongoDB in `docker-compose`

Uncomment the following line under `cti-stix-store-repository`: 

`# entrypoint: /entrypoint.sh mongod --auth`

### 5. Restart stack
