
***
# Peer review of fit results
***

Once the initial fitting process has been completed, the next step of the procedure is peer review. The following outlines the steps you will need to take in order to review someone's fits and each will be described in more detail below: 

* Make sure you have the main repo added as the remote upstream
* Make sure you are located on the main branch of your forked repo
* Pull any changes from the upstream repo
* Create a local branch and merge the changes
* Check the fits
* Add and commit any changes 
* Push back up to the branch from which the PR came for final review

## Adding remote upstream

Git process:

* `git remote add upstream git@github.com:ACES-CMZ/WP2_pilot.git` (only need to do this command once.)
   * If you do `git remote -v`, you should see `origin` pointing to your name and `upstream` pointing to `ACES-CMZ`.
* `git checkout main`
* `git pull upstream main`
* Do “Step 1” in the github command line instructions; they may look like this:
  * `git checkout -b s1.INDEX.scousepy main`
  * `git merge origin/s1.INDEX.scousepy`
* Modify run_scouse_chunks.py and check fits
* `git add all`
* `git commit -m “fitting checked and completed #INDEX+1”`
* `git push <remote repo> <your branch name>:<original branch name>`
  * Example:
  `git push git@github.com:jdhenshaw/WP2_pilot.git jdhenshaw-test_workflow:test_workflow`