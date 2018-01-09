# UNFETTER builds in corporate environments
UNFETTER has been deployed in several corporate environments.  The following are notes related to building and deploying. This includes configuring UNFETTER to pull from custom mirrors and proxies.

## UNFETTER builds
At build time, UNFETTER requires a connection to base [Docker](https://hub.docker.com/) images, [Alpine Linux](https://pkgs.alpinelinux.org/packages) packages and [NPM](https://www.npmjs.com/) packages. 

### Docker images
UNFETTER [Docker](https://www.docker.com/what-docker) images are configured in every projects respective `Dockerfile`.  Several of the images extend from the official [Node](https://nodejs.org/en/) distribution.  This distribution uses [Alpine Linux](https://alpinelinux.org/about/) for a small image footprint.  Additionally the images use the `Node 9.x` releases. `Node 8.9+ LTS` should also work.  Note `Node 6.10.+ LTS` has also worked, but not been tested in some time.  We did expect to begin using the `async` and `ES6 module` imports natively in the Node 9.x and 8.9+ LTS series.  In other words, the first line `FROM node:9.2-alpine` in `Dockerfile` can be changed to better fit your organization.

### Alpine Linux
UNFETTER [Docker](https://www.docker.com/what-docker) images are configured in every projects respective `Dockerfile`.  UNFETTER extends [Alpine Linux](https://alpinelinux.org/about/) for a small image footprint.  Note that `Alpine Linux` uses binaries built with `musl libc`. To configure your corporations `Alpine Linux` packages repository, custom mirror or proxy, go to the respective projects `docker` folder and edit the `set-linux-repo.sh` script.  This script will be read when building the `Docker` image.

In other words, open `set-linux-repo.sh` and remove the comment for the following lines.  And set the urls to your organizations mirrors or proxy.  This needs to be done for every project with a `Dockerfile` at its root.
```
# ALPINE_MAIN=http://dl-cdn.alpinelinux.org/alpine/v3.6/main
# ALPINE_COMMUNITY=http://dl-cdn.alpinelinux.org/alpine/v3.6/community
# mv $REPO_FILE $REPO_FILE.orig
# touch $REPO_FILE
# echo $ALPINE_MAIN >> $REPO_FILE
# echo $ALPINE_COMMUNITY >> $REPO_FILE
```
Please note, that a similar technique will work if your preference is to use a different Linux distribution.  Simply extend our preferred distro in the `Dockerfile` and set the package repo in `set-linux-repo.sh` Note package repos are not compatible across distros ie. Alpine Linux musl libc binaries will not work with a CentOS distro.


### Node Package Manager
UNFETTER [Docker](https://www.docker.com/what-docker) images are configured in every projects respective `Dockerfile`.  Several of the images extend from the official [Node](https://nodejs.org/en/) distribution.  Therefore the image will have installed the `npm` or node package manager command.  This command is used to build several of the backend and front end projects. To configure your `npm` command to use your organizations custom mirror or proxy for `npm` edit any reference to a `docker/set-npm-repo.sh` file.  Once you find the file, uncomment and set your url in the following lines.
```
# NPM_REPO=https://registry.npmjs.org/
# npm config set registry $NPM_REPO
```

### Build UNFETTER-UI
UNFETTER-UI is an [Angular](https://angular.io/) project.  It makes use of [Angular CLI](https://cli.angular.io/), in addition to [sass](http://sass-lang.com/). Angular CLI and a sass binary are installed via the `npm install` command.  When installing `npm` will either look for a precompiled `sass` binary or will fetch and build a new binary.  It is possible to prefetch the [sass binary](https://github.com/sass/node-sass/releases) of your choice.  It is also possible to configure node to fetch node headers need to build a binary for your specific arch and node version.  
TODO: add env settings needed to achieve the above
TODO: list known compatible node sass binary versions to node versions.  The install process will report a version mismatch for the patient
