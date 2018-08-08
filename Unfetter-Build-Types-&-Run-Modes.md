# Overview

### Build Types
* Demo
* Development
* Deploy

### Run Modes
* DEMO
* UAC
* TEST

---

## Build Types

The build type for Unfetter is determined by the `docker-compose` yaml file that's used to build the project.  Currently, only the UI and API containers different between build types.

|             | UI                           | API                   |
|-------------|------------------------------|-----------------------|
| Demo        | Nginx Served                 | pm2 + clustering         |
| Development | Angular Served + Live reload | Nodemon + Live reload |
| Deploy       | Nginx Served                 | pm2 + clustering      |

### Demo

docker-compose file: docker-compose.yml

`docker-compose up`

Compatible run modes: DEMO

Description: This mode will download Unfetter's docker images from Dockerhub.  This build type is currently incompatible with UAC.  

### Development

docker-compose file: docker-compose.development.yml

`docker-compose -f docker-compose.yml -f docker-compose.development.yml up`

Compatible run modes: DEMO and UAC
Default run mode: UAC

Description: This mode will build Unfetter from source.  The API and UI will be running with live reloading for code changes.  This mode is not for multi-user setups.

### Deploy

docker-compose file: docker-compose.deploy.yml

`docker-compose -f docker-compose.yml -f docker-compose.deploy.yml up`

Compatible run modes: DEMO and UAC
Default run mode: DEMO

Description: This mode will build Unfetter from source.  The UI will be precompiled and served through nginx.  The API will be deployed in a cluster with PM2.  This is the ideal run mode for multi user setups.

## Run Modes

Run modes are set in the docker-compose yaml file that's used to build the application.  To change run mode, all instances of the variable in the yaml file must be edited to the desired mode.

```
# Options: UAC, TEST, DEMO
- RUN_MODE=DEMO
```

Additionally, the unfetter-ui run mode is determined by its entry point:

```
entrypoint:
- npm
- run
# Options: serve:docker:dev:uac, serve:docker:dev:demo
- serve:docker:dev:uac
```

### DEMO

This mode requires the least configuration.  A hidden mock user will be created but functionality of user-related features is not guaranteed.  Various sections of the web site will be blocked off in this run mode.

### UAC

This mode enabled UAC through GitHub OAuth.  This mode -requires- various configurations to made before the application will run.

For more information, see: [Unfetter UAC Guide](https://github.com/unfetter-discover/unfetter/wiki/GitHub-UAC-Configuration)

### TEST

The TEST mode is for Unfetter developers only.  The unit tests currently using this mode do not require any changes to the docker-compose file, as the tests will set the mode themselves.