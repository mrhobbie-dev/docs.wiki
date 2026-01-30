# Git Basics

Git username: **mrhobbie-dev**

Git private email: **253129639+mrhobbie-dev@users.noreply.github.com**

The following SSH key was added to your account (no password was associated with this key):

**linux-ubuntuSHA256:cNbcPO7YiiwUaBFhrjexHEJWhYhk0/QibV8z9j2kC10**

## Creating a new repository

- Created a new respository *name of repository*
- Created a new folder in *local path for example /var/usr/html/directory*
- git clone *git@github.com:mrhobbie-dev/newRespositoryName.git* 

## Cheatsheet
This is a reference list of the most commonly used Git commands. 

### Commands related to a remote repository:
git clone git@github.com:USER-NAME/REPOSITORY-NAME.git
git push or git push origin main (Both accomplish the same goal in this context)

### Commands related to the workflow:
git add .
git commit -m "A message describing what you have done to make this snapshot different"

### Commands related to checking status or log history
git status
git log

### The basic Git syntax is program | action | destination.
For example,
git add . is read as git | add | ., where the period represents everything in the current directory;
git commit -m "message" is read as git | commit -m | "message"; and
git status is read as git | status | (no destination)./
