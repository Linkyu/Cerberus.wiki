In essence, we follow the [gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), although manually set up.

The master branch is *only* for stable release. Any merge request is to be validated by at least another collaborator.

Development is to be done on "feature" branches that are cloned from the "develop" branch. The standard branch types are "feature", "bug", "poc", and "enhancement".

Naming convention for the branches are as follow: `issueNumber-branchType-branchName`. For example, a branch created for working on issue [#5](https://github.com/Linkyu/Cerberus/issues/5) would be named `5-poc-socket_clustering`.

Once development on the side branch is completed and the issue solved, it can be merged into the "develop" branch.