# GitHub Branches

All work that you do should be scoped to a particular issue in the GitHub issue tracker.

Here are the steps you should take when working on an issue:

1.  Create a new branch whose name has the form `{github-user-id}/#{issue-number}`.  Example: `gmcfall/#615`
2.  Complete your work in that branch.
3.  Merge any new changes from the `master` branch into your branch, and resolve any conflicts that might arise.
3.  Run `mvn install` on the entire build to ensure that you did not break anything.
4.  Submit a pull request.  The name of the pull request should be of the form `closes #{issue-number}`.  Example: `closes #615`


# Sprint Management
We run two week sprints.
We are using [Waffle](https://waffle.io/konigio/konig) to manage our backlog.

For sizing estimates, let's assume that one story point is equal to 4 hours of effort (half a work day).
