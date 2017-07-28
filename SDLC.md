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