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

When Mergin a pull request
===
Make a new tag for the current state of master. Put the date (or something very descriptive) as the tag name. This way if things go wrong - we still have access to the last known working state of the addon.

After you merge the pull request, update the Changelog page with the date as well as the pull request number. This should be done for all merged pull requests. 


