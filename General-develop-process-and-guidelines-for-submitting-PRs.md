Just some general guidelines of how the workflow for the addon has been up to now as well as how you should submit PRs. 

PRs
=====
If you'd like to submit a PR - please make sure to make it against the `develop` branch.

Contributors
======
All work ought to be done in the `develop` branch. If you're working on something substantial - it's recommended to work off of your own separate branch, but it's not a hard or fast rule. Please try to be as detailed as possible with your commits. 

When you're ready to merge into master; make a new tag for the current state of master. Put the date (or something very descriptive) as the tag name. This way if things go wrong - we still have access to the last known working state of the addon.

A changelog ought to be written as well with the date of the merge. It ought to contain notes of everything that was merged into `master` from `develop` on that day. 

It's up to you how to write the changelog but I tend to just use `git log` which can provide a nice detailed log output of past commits.  

`git log <tag or sha>..HEAD`

This will return all the commits from the specified tag or sha to the current state of `master` which should at this point contain changed merged in from `develop`

Add a new wiki page for the new changelog. 