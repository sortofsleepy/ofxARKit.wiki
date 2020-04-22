Just some general guidelines of how the workflow for the addon has been up to now as well as how you should submit PRs. 

(rough draft - will remove this message when considered complete)

Pull Requests
===
If you'd like to submit a Pull Request - please make sure to make it against the `develop` branch. Also please include in your PR title depending on what your Pull request is about:

* MAJOR_CHANGE - for any substantial changes ie 
  * Any changes that span multiple files involving large chunks of changes
  * Any new features you'd like to add 
  * Deleting a file 

* FIX - for anything simple such as  
  * Adding a single function 
  * Updating documentation 
  * spelling mistakes 

Please also be very descriptive in your title. If it's too ambiguous I might refuse your pull request and ask you to re-submit. 

Mergin into `master`
===========
You should never ever directly push into master. It is intended for code that is known to be in a mostly bug-free state. Instead, file a pull request from `develop` against `master` and then merge. This way the change log almost writes itself within the pull request. 

When you're done, add a new entry to the wiki with a link to the pull request. 
 
