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
| Demo        | Nginx Served                 | Node                  |
| Development | Angular Served + Live reload | Nodemon + Live reload |
| Build       | Nginx Served                 | pm2 + clustering      |

### Demo

docker-compose file: docker-compose.yml

`docker-compose up`

Compatible run modes: DEMO

Description: This mode will download Unfetter's docker images from Dockerhub.  This build type is currently incompatible with UAC.  

### Development

docker-compose file: docker-compose.development.yml

`docker-compose -f docker-compose.development.yml up`

Compatible run modes: DEMO and UAC
Default run mode: UAC

Description: This mode will build Unfetter from source.  The API and UI will be running with live reloading for code changes.  This mode is not for multi-user setups.

### Deploy

docker-compose file: docker-compose.deploy.yml

`docker-compose -f docker-compose.deploy.yml up`

Compatible run modes: DEMO and UAC
Default run mode: DEMO

Description: This mode will build Unfetter from source.  The UI will be precompiled and served through nginx.  The API will be deployed in a cluster with PM2.  This is the ideal run mode for multi user setups.

---

## Run Modes


