# Package Deployment

Travis-CI automatically deploys snapshot and release packages to the appropriate Sonatype repository after every successful build of of the master branch.

The conditions by which the repository is determined is as follows:
* If the package version ends in `-SNAPSHOT` the package will be deployed to the Sonatype snapshot repository
* If the package version **does not** end in `-SNAPSHOT` the package will be deployed to the Sonatype release repository (and propagated to maven central)

Deployed snapshots may 'overwrite' other snapshot deployments, but a release version is not allowed to overwrite an already deployed release with the same version.

As a consequence, our version strategy should be as follows:

1) work on master with package version``x.x.x-SNAPSHOT`` for several commits - deploys are to snapshot repository and each new snapshot 'overwrites' the last snapshot
2) decide to make a release, create a branch for the release and use ``mvn versions:set -DnewVersion=x.x.x`` to update the appropriate package versions to no longer include ``-SNAPSHOT``, commit & merge the branch to master to invoke a Travis-CI build that will deploy on success to the release repository
3) immediately use a new pull request to update the package version on master to again be a snapshot version (e.g. ``mvn versions:set -Dnewversion=y.y.y-SNAPSHOT`` where ``y.y.y`` is the desired version number which follows ``x.x.x``) 