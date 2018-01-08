# Quick Note
As the Unfetter Team grows, we are trying to be more thoughtful in describing what Developers should know.  

The below is a list of tools, standards, and processes we follow.  

# Tools
These are the tools we use and how we use them.
## Version Control
* We use GitHub for our version control
* Our main branches are the Master branch and the Develop branch
     * The Master branch is where our releases are tagged from.
     * The develop branch is where any working code is pushed to.  It should not break Unfetter
     * We are following the [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) process
     * Feature Branches are either named as "issue-<number>" based on the GitHub issue it cooresponds to.
     * Larger feature branches, that incorporate multiple Issues, can be named "descriptive-title" using "-" to separate works.  Don't make it too big
     * Branches are rebased, usually merged onto develop branch.