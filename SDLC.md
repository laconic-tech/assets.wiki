# Tooling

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
```
git checkout master
git pull
git checkout -b feature/JIRA-XXX-short-description-of-feature
```

You can now start modifying the code, once you are happy and want to commit changes you should run:
```
git status  # to see what are the files that changed
git add .   # add any new files so that they start being tracked by git
git commit -am "JIRA-XXX: some message regarding the changes" # to create a commit 
```
It is important that just by creating a commit nothing really happens on the remote git server, for this commit to be sent to the server, it needs to be `pushed`

To do this, execute:
```
git push
```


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