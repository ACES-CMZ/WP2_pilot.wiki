
***
# Peer review of fit results
***

Once the initial fitting process has been completed, the next step of the procedure is peer review. The following outlines the steps you will need to take in order to review someone's fits and each will be described in more detail below: 

* Assign yourself a PR and perform a quick review 
* Make sure you have the main repo added as the remote upstream
* Make sure you are located on the main branch of your forked repo
* Pull any changes from the upstream repo
* Create a local branch and merge the changes
* Check the fits
* Add and commit any changes 
* Push back up to the branch from which the PR came for final review

## Quick review of the initial PR

Note that all pull requests have to undergo a review by a researcher other than the person who created the PR. This also applies to the initial fitting. A quick look at the PRs listed in the main repo will show that a review is required. 

To get started, the first thing you want to do is assign yourself to a PR. This can be done on the right-hand side of the PR screen...

![image](https://user-images.githubusercontent.com/11787340/179717042-8645fbaa-0a0e-49d3-a0c0-888871171928.png)

navigate to "assignees" and add yourself to the PR. 

To get the initial fitting into a state where you can check the results, you will next need to perform a review. There isn't much to be done here as the main review process will be outlined below. Firstly, click on "add your review"...

![image](https://user-images.githubusercontent.com/11787340/179717383-43df7bf5-09a8-4cea-80fb-8662379ad49f.png)

At the top right navigate to green button "Review changes". This will open a drop down menu where you can add a comment, something like "Beginning review process" and then toggle the "approved" button. 

![image](https://user-images.githubusercontent.com/11787340/179717687-275c807d-9231-4565-a8da-6c164edf27bd.png)

Once complete, the PR should look something like this...

![image](https://user-images.githubusercontent.com/11787340/179717960-fb0c359c-3ff8-431a-90e9-5c34c3cc907a.png)

The first thing you may notice is that there are conflicts in the `run_scouse_chunks.py` script. Click on the "resolve conflicts" button that will take you to the next page. 

![image](https://user-images.githubusercontent.com/11787340/179718208-bd11d2fa-61b3-432f-b1c8-23aa5715e6ec.png)

The conflicting lines are highlighted. You can simply delete the conflicting lines. Do do this, cross-reference the chunkID with that of the PR. In the example above, the PR refers to chunk 20. So we can simply delete the lines referring **in this case** to chunk 21 as so...

![image](https://user-images.githubusercontent.com/11787340/179718540-9438e368-81eb-47f5-adda-775296bb22f0.png)

Note how the highlighting has now been removed and the "Mark as resolved" button is now clickable. Clicking on this will produce a green button "Merge". Clicking this will return you to the PR which should now look like this...

![image](https://user-images.githubusercontent.com/11787340/179718887-b9652c53-d098-4843-8e50-719af1b0dbe7.png)

My comment is included above and the review process can begin. 

**Note that this is the beginning of the review process. Do not click on the "Merge pull request" green button**. Instead continue with the instructions below to continue the review process from the command line. 

## Adding remote upstream

The first thing that we want to do is make sure that the main repository is added and linked to your fork. If you followed the instructions outlined in page 1 of this wiki, then this should already be the case. To double check first type...

`git remote -v` 

if everything has been set up correctly then you should see something like...

`origin	https://github.com/jdhenshaw/WP2_pilot.git (fetch)` <br>
`origin	https://github.com/jdhenshaw/WP2_pilot.git (push)` <br>
`upstream https://github.com/ACES-CMZ/WP2_pilot.git (fetch)` <br>
`upstream https://github.com/ACES-CMZ/WP2_pilot.git (push)`

If the upstream isn't there you will need to type...

`git remote add upstream https://github.com/ACES-CMZ/WP2_pilot.git`

You can type `git remote -v` again to ensure this now exists. **Note that you can skip this step if the remote upstream was there to start with**.

## Checkout to the main branch

This should be self explanatory but to begin, make sure you are on the main branch by typing...

`git checkout main`

## Pull changes from main to local branch

Here we want to pull the latest version of the main branch to our local branch. This can be done by typing...

`git pull upstream main`

## Preparing for fit checking

This next step of the process follows the first few command line instructions outlined in GitHub for merging a pull request. Though note that we potentially want to make modifications so we don't want to follow these instructions through to completion. We start out by creating a local branch and merging the changes from the PR branch into here for inspection...

`git checkout -b s1.[chunkID].scousepy main` 

**The next step will look slightly different depending on how the fitting was performed**. If the fitting was run prior to forking of the main branch, you should run the following...

`git merge origin/s1.[chunkID].scousepy`

If this does not work (error msg: "merge: origin/s1.22.scousepy - not something we can merge"), you will need to pull the changes from the fitters remote repository, which will look something like...

`git pull https://github.com/USERNAME/WP2_pilot.git s1.[chunkID].scousepy`

for example...

`git pull https://github.com/aschmiedeke/WP2_pilot.git s1.22.scousepy`

where the chunkID is the chunk we are wanting to check that has been fitted by someone else in the team.

## Check the fits

To begin the checking procedure, we first need to modify the `run_scouse_chunks.py` script. Namely you will need to update the following lines

> s1file='s1.[chunkID].scousepy' # You will need to update these accordingly!! <br>
s2file='s2.[chunkID].scousepy' # You will need to update these accordingly!!

Secondly, you will need to modify the stage 2 command setting `refit=True`. This will allow you to re-enter the fitter, but this time all of the model solutions that are displayed are those selected by the other user (as opposed to `ScousePy`'s initial guesses based on the `SNR` and `alpha` parameters...

`s = scouse.stage_2(config=config_file, refit=True, s1file=s1file, s2file=s2file)`

At this point you will need to check through the fits. This process should be much quicker than making the fits yourself. If you disagree with any of the users fits, or a better solution can be found, the fits can be modified. Changing the fits will automatically update the s2.[chunkID].scousepy file as well as the output file produced on completion. 

## Add and commit any changes

Once the fit check is complete add your changes and commit them using...

`git add -A` <br>
`git commit -v -m "[commit statement"]` <br>

**Be sure to tag the relevant PR in your commit statement**.

## Push changes

Now we want to push the changes. To do this use the following...

`git push <remote repo> <your branch name>:<original branch name>`

An example of this would be the following...

`git push git@github.com:jdhenshaw/WP2_pilot.git jdhenshaw-test_workflow:test_workflow`

This will push the changes to the remote repo and update the PR. At which point further review will be necessary.

## Summary
***

In short, the above process will look something like the following...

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