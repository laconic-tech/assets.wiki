# Tooling
## High Level View - Development Cycle
![](https://github.com/laconic-tech/Site/blob/master/docs/images/sdlc%20workflow%20-%20feature%20branch.png?raw=true)

## High Level View - Integrating Branch
![](https://github.com/laconic-tech/Site/blob/master/docs/images/sdlc%20workflow%20-%20integrate%20branch.png?raw=true)

## Issues and Change Management
### Templates

## Source Control
### Git Workflow - Setup
Create an SSH key by executing the following command in your git-bash terminal and answering the questions;
```bash
ssh-keygen
```
Your public key can be found by executing:
```bash
cat ~/.ssh/id_rsa.pub
```

Copy the results and add them to your Git account.

### Git Workflow - Release and Branching strategy
#### Branches
```
* master     --> Contains current unstable code
* release/   --> Once we are ready to take a release candidate, we create a release branch. Normally no new features are introduced here.
* bugfix/    --> Bug fixes on a released version, which then are integrated into the correspondent release branch.
* feature/   --> Each new feature is developed on a separated branch, which then is integrated through a `pull-request` into the desired target branch. Normally back to `master`
```

### Git Workflow - Hands on guide
#### Starting a new feature
First step is to create a feature branch, we want to include the JIRA (or whatever ticket system we are using) in the branch name so that it can be easily recognised.
```bash
git checkout master # switch to master
git pull            # get the latest version
git checkout -b feature/JIRA-XXX-short-description-of-feature # create a new branch and switch to it
```

You can now start modifying the code, once you are happy and want to commit changes you should run:
```bash
git status  # to see what are the files that changed
git add .   # add any new files so that they start being tracked by git
git commit -am "JIRA-XXX: some message regarding the changes" # to create a commit 
```
It is important to note that just by creating a commit nothing really happens on the remote git server, for this commit to be sent to the server, it needs to be `pushed`

To do this, execute:
```bash
git push
```
Although this will push your changes to the git server, they are still in your branch so there is nothing to worry in terms of breaking functionality in `master` or any other branch. 

Keep repeating the steps above until you've finished implemented your feature. 

#### Integrating your changes into master
**TODO**: Create pull-request instructions

#### Dealing with conflicts
Sometimes there will be conflicting changes on your target branch, the way to deal with these is by performing a rebase operation. Rebase basically means that all your local commits will be rewinded and re-applied one by one on top of the latest change in `master`. This way the history will be kept unmodified

To rebase your branch into `master`
```bash
git fetch # retrieve any changes to the intermediate repository
git rebase origin/master # start the rebase operation
```
In case there are conflicts on one of the changes, `git` will stop the rebase operation and ask you to deal with the conflict. You can see which files need attention by executing
```bash
git status
```

All files that show up in `red` have conflicts, and need to be merged manually. Open the file and fix the conflicts to your best ability. Once you are done, you can mark the conflict as resolved by
```bash
git add path/to/conflicted/file 
git rebase --continue # move on to the next change
```
alternatively, if you want to mark all files as resolved you can also execute:
```bash
git add .
git rebase --continue # move on to the next change
```
In some particular cases, git might stop and ask you to fix conflicts but no files are shown as conflicted in this case you can execute:
```bash
git rebase --skip
```
Once all of your commits have been rebased then you can push your changes to origin
```bash
git push --force # --force is required given that we have overwritten the history of the branch by doing the rebase (because we've inserted commits in the history of our branch)
```

### Git - Useful commands
* `git log`: shows history of changes on our local branch
* `git fetch`: refresh intermediate git repository
* `git stash`: move our local changes to a temp stash
* `git stash pop`: remove an item from the stash
* `git stash show`: show what is on the stash

## Continuous Integration
### Jenkins

## Artifacts
### Artifactory

## Deploying
### Ansible
### Ansible Tower
### Database Management

## Monitoring Applications
### Process Monitoring
### Log Aggregation
### Metrics
#### Dashboards
### Metrics