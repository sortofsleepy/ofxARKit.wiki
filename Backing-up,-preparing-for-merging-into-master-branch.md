In the event you ever need to go back a version after an update, `master` is always tagged prior to merging from develop. Each tag is named for the date on which a merge from `develop` to `master` occurs. 

A changelog will always be written as well with the date of the merge. It will contain notes of everything that was merged into `master` from `develop` on that day. 

To get a nice detailed log output, run 

`git log <tag or sha>..HEAD`

This will return all the commits from the specified tag or sha to the current state of `master` which should at this point contain changed merged in from `develop`
