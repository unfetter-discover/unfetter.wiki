# Quick Note
As the Unfetter Team grows, we are trying to be more thoughtful in describing what Developers should know.  

The below is a list of tools, standards, and processes we follow.  

# Tools
These are the tools we use and how we use them.
## Version Control
* We use GitHub for our version control
* Our main branches are the Master branch and the Develop branch
     * The Master branch is where our releases are tagged from.
     * The develop branch is where any working code is pushed to. It should not break Unfetter
     * We are following the [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) process.
     * Feature Branches are either named as "issue-<number>" based on the GitHub issue it corresponds to.
     * Larger feature branches, that incorporate multiple Issues, can be named "descriptive-title" using "-" to separate words. Don't make it too big.
     * Feature Branches are rebased, usually merged onto develop branch.
     * Feature branches are merged, via Pull Requests.  
     * When a PR is approved and merged, we try and use the squash commit options. This gives a cleaner, linear commit history.
     * Commit messages should be detailed. If a commit fixes a particular Issue, then the commit message should specifically say " Fixes unfetter-discover/unfetter#issuenumber", which will automatically link the commit to the issue, and will close the issue when that commit is merged to the develop branch.

## Issue Tracking
* We use the GitHub Issue tracker for all issues. All pull requests will have at least one accompanying Issue.
* All issues for Unfetter-Discover are in the [Unfetter](https://github.com/unfetter-discover/unfetter) repo of the [Unfetter Discover](https://github.com/unfetter-discover) GitHub organization.
## User Interface
* Unfetter makes use [Angular](https://angular.io/docs) and [Typescript](https://www.typescriptlang.org/docs/home.html) for its user interface.
* Components should follow a semblance of the [styleguide](https://angular.io/guide/styleguide).  Which is loosely enforced by the CLI build tool.
* CSS
* Unfetter uses Angular CLI which uses [SASS preprocessor](sass-lang.com/documentation/frames.html#!file.SASS_REFERENCE.html)].
* Uses [Flex Box](https://css-tricks.com/snippets/css/a-guide-to-flexbox).
* Does not use [Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout), due to support for older browsers.
* The UI is designed using the [Google Material Designs](https://material.io/guidelines) methodology
     * [Color Palette](https://material.io/guidelines/style/color.html#color-color-palette)
     * [Icons](https://google.github.io/material-design-icons)
     * [Angular Material Design Implementation](https://material.angular.io)
### Building The UI
Unfetter uses [Angular CLI](https://cli.angular.io) to bundle, zip, and transpile its user interface into deployable javascript and assets.

# Deployment
Unfetter is built as a set of [Docker](https://docs.docker.com) containers.  Deployment of the multiple containers is orchestrated by [Docker Compose](https://docs.docker.com/compose) 

The Docker images extends the Alpine Linux for a minimal footprint

# Proxy Load Balance
Unfetter uses the [NGINX](https://www.nginx.com/resources/wiki/) web server to load balance UI asset and micro service requests.  If running locally for demo, Unfetter generates self signed SSL certificates.  For production deployment, a valid SSL certificate is highly recommended

# Microservice architecture with Docker
* Uses RESTful inspired webservices
* API built on the the [JSON API](http://jsonapi.org) standard.
* Uses Node 9.X or 8.X LTS to run its backend web services.
* Uses [Swagger](https://github.com/swagger-api/swagger-node) to document is forward facing endpoints.

# Testing
Unfetter uses test driven development methods.  More information will be coming.

# Linting
* Unfetter uses Linting, extending the 'airbnb-base' for its javascript projects.
* Angular CLI UI linting extends [Codelyzer](https://github.com/mgechev/codelyzer).
# Database
* There are two Mongo collections.  One for all the STIX and MitreAttackPattern data, the other is for configuration of Unfetter.
* Unfetter makes use of [Mongodb](https://docs.mongodb.com/manual/introduction).
# Debugging
* Here is how you debug node in docker with vs code
1. go to the debug tab
1. click the gear to bring up `launch.json`
1. add the following configuration to the list:
```
{
  "type": "node",
  "request": "attach",
  "name": "unfetter API",
  "address": "localhost",
  "port": 5555,
  "localRoot": "${workspaceRoot}/(place route to unfetter store here)/unfetter-discover-api",
  "remoteRoot": "/usr/share/unfetter-discover-api",
  "protocol": "inspector"
}
```