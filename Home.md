The Unfetter repo for the Unfetter Discover GitHub organization houses the main control software to stand up and run Unfetter Discover.  Unfetter Discover is built using Docker Containers to logically break apart the code, and uses REST services between those containers.

# Directory Structure
in progress
# Running Unfetter Discover for developers
in progress
# Testing Unfetter Discover
Unfetter Discover has unit tests in the following project. The team is in the works to have them under a Jenkins CI.  

### To run the test manually
For the API, we have Swagger Unit test,

    cd unfetter-discover/unfetter-store/unfetter-discover-api
    npm run test

    cd unfetter-discover/unfetter-store/unfetter-ctf-ingest
    npm run test


For the UI, we have Angular Jasmine Unit tests, run with Karma.  The tests are written in the <component>.spec.ts files.  Simply add a new file with this convention to have your tests picked up.

    cd unfetter-discover/unfetter-ui
    npm run test

You should see output on the command line as well as Chrome should open a new window.

# The Unfetter Team's Dev Process
The Unfetter team uses a feature branch and pull request model for development

Details at the [Unfetter Developer's Page](unfetter-developer)

## For internal developers
* Create a Github issue in [unfetter-discover/unfetter](https://github.com/unfetter-discover/unfetter/issues)
* From the latest `develop` branch, checkout a new feature branch. Prefix the branch with an `issue-` or just give the branch a descriptive name.

>
    git checkout develop
    git fetch --all -p && git pull
    git checkout -b issue-000
* Edit your files, add them to the index and commit them as you normally would.  When adding a commit message you can specify the issue number.
>
    git add .
    git commit -m "unfetter-discover/unfetter#<issue-num>"
* Push your files to the remote origin
>
    git push --set-upstream origin issue-000
* Optionally, rebase against the latest develop branch
>
    git checkout develop
    git fetch --all -p && git pull
    git checkout -
    git rebase develop
    git status
    git push [-f]
* Check lint and tests
>
    npm run lint
    npm run test
    npm run build:aot:prod # ui only
* Open a Pull Request in the respective project. ie; [ui](https://github.com/unfetter-discover/unfetter-ui/compare), [store](https://github.com/unfetter-discover/unfetter-store/compare), or [unfetter](https://github.com/unfetter-discover/unfetter/compare) Be sure to select `develop` as the base branch and `issue-<num>` as the compare branch. 

## For external developers
External developers use a Git fork vs. Git branch model.  Notes coming soon...