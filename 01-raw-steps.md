```
???some header???

???learning objectives???

???time estimation???

???technical level???

???basic should know???

all these briefly, bullet points

no change to story, narrative, steps
only proofread if any typo, or inaccurate intepretation
```

## Story

a client called
local research project
had been using webapp AI with manual copy-pasta style

i recommended using desktop apps
client didn't know
then we walked through together

the setup then asking about computer use and permission
client asked enthusiastically about how to securely set this up.

this was the part that i warned this client, and every beginner, ... to not step in if you do not feel ready.
today, felt like my client was ready.

i repeated the risks, and safety practices.
verified gaps on the client's technical literacies.
and slowly walked through a few potential catastrophic events 
these may still happen even with a good security practice.
reversibility is the key.

verified acceptable risks, and training gaps.
and here
born to this lab

basic local version control setup with `git`
in this lab, we will walkthrough a simple secured setup for a local project with version control functionalities from `git`. this will give any project a full reversibility and changes control if execute correctly.

note that we will not dive into more advanced techniques such as branching, or github-remote connection.
the purpose of this lab is only to introduce local control on a single branch dynamics.

## Narrative

assume user with terminal CLI, linux or macOS
we will create a new project folder, 
create a file `testfile-1.txt`,
then commit to version `v1`.

next, assuming that there are changes to a new version.
we will plant the new version with two verification FLAGs: change in `testfile-1.txt` and create a new `testfile-2.txt`.
then, this version will be committed as version `v2`.

last, you will learn how to revert different versions, 
and compare them, 
then return to the most recent version.

## STEPs

### 0: install git on terminal

- [ ] open terminal
- [ ] `git --version`
	if you don't have `git` installed on your system, you will get an error message. continue:
	- [ ] ask AI `how to install git on linux, macOS terminal cli` and follow, or
	- [ ] (for linux) `sudo apt update && sudo apt install -y git`
	- [ ] (for macos) `xcode-select --install`
	- [ ] (also for macos if using `homebrew`) `brew update && brew install git`
- [ ] `git --version` 
	confirm installation success
- [ ] run these with your info
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 1: git init local project

- [ ] `mkdir -p test-project && cd test-project`
	create local project folder, and get inside
- [ ] `ls -la`
	note a clean folder
- [ ] `git status`
	note error message "fatal: not a git repository (or any of the parent directories): .git"
- [ ] `git init`
	initialize this location as your root of git-project folder
- [ ] `git status`
	note the message "No commits yet"
- [ ] `pwd && ls -la`
	note the current path to this location, this is the git-project root. also, note `.git` folder, this keeps records of any local `git commit` (coming up in next steps) for version/commit control and tracking; lose this folder, you will lose all local version records.

### 2: project change to v1

- [ ] `echo "this is testfile-1 version1." > testfile-1.txt`
- [ ] `cat testfile-1.txt`
- [ ] `ls -la`
	verify that `testfile-1.txt` was created with the message.

### 3: staging and commit v1

- [ ] `git status`
	this command overviews file changes between the current commit version (without `testfile-1.txt` in step-1) vs the current working version (with `testfile-1.txt`).
- [ ] `git add testfile-1.txt`
	this command adds `testfile-1.txt` to staging
- [ ] `git status`
	note the key `new file` for files in staging
- [ ] `git commit -m 'v1'`
	this command commits the staging to a new local version. note also that this moves you to a new current commit version, with a new commitID. this will be our first time to get the commitID, continue this command
- [ ] `git log`
	this command shows logs of local commit versions. take note of the commitID looking something like this `5ac06cc3f27a28a5cd28b78cada3281644f8ecc3`
- [ ] `git status`
	note the message of current project status

### 3: project changes to v2

- [ ] `echo "this is testfile-2 version1." > testfile-2.txt && cat testfile-2.txt`
	create `testfile-2.txt`
- [ ] `echo "more text" >> testfile-1.txt && cat testfile-1.txt`
	modify `testfile-1.txt`
- [ ] `ls -la`
	note the current project contents with 2 files and `.git` folder

### 4: view changes

- [ ] `git status`
	note from the message. you should see i) in "Changes not staged for commit:" section -> `modified: testfile-1.txt` and ii) in "untracked files:" section -> `testfile-2.txt` 
- [ ] `git diff testfile-1.txt`
	this command compares changes on the file.

### 5: staging and commit v2

- [ ] `git add . && git commit -m 'v2'`
	this command adds ALL changes to staging, and commit to a new version
- [ ] `git log`
	verify that you are now at a new commit version, with new commitID.

### 6: compare commit versions

- [ ] `git log`
	note both commitIDs. you may truncate to 7-digit, e.g.,  `5ac06cc3f27a28a5cd28b78cada3281644f8ecc3` -> `5ac06cc`
- [ ] `git diff [commitID-v1] [commitID-v2]`
	note the change report

### 7: change version

- [ ] `git status`
	verify nothing left changes in the current working version. if there are changes, commit this current working version before changing to different versions. this will help with a clean process returning to this current working version.
- [ ] `git branch`
	note your current branch name, likely `master` or `main`. this branch name will be our returning point in case we get lost.
- [ ] `git checkout [commitID-v1]`
	this command checkouts a different version.
- [ ] `ls -la && cat testfile-1.txt`
	verify that you are now back in v1 version; only the `testfile-1.txt` is in the project folder, and the content inside reflects the first version of the file.
- [ ] `git log`
	verify that you are on v1 version, and you only can see one version in the commit log. you lose commitID-v2?
- [ ] `git reflog`
	this command references all version changes in the past. find commitID-v2?
- [ ] `git checkout [branchName]`
	this command returns you to the most recent working version, or if you have specific commitID `git checkout [commitID-v2]`
- [ ] `ls -la && git log && cat testfile-1.txt`
	verify that you have a safe return.

## Summary

```
??? use questions to derive the summary points ???
??? follow learning objectives to make it consistent ???
??? have some extra self-learning questions ???
```