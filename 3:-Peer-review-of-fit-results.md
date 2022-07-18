
***
# Peer review of fit results
***

Peer review main steps

* 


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