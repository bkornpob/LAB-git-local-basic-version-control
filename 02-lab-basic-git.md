# Lab: Basic Local Version Control with Git

> *Building reversibility and change control into local projects before handing tools or AI access to your computer.*

## Lab Overview

- **Learning Objectives**
  - **Initialize** a local Git repository and understand what the `.git` folder protects.
  - **Track and commit** project snapshots using the `git status` → `git add` → `git commit` workflow.
  - **Inspect and compare** file changes and commit history using `git diff` and `git log`.
  - **Safely navigate** between past and current versions using `git checkout` and `git reflog` without losing work.
- **Time Estimation**
  - ~20–30 minutes (including Git installation if not already installed).
- **Technical Level**
  - Absolute Beginner (no prior Git or programming experience required).
- **Basic Should Know**
  - How to open the Terminal app on macOS or Linux.
  - How to type or copy-paste a command and press `Enter`.
  - Basic awareness of folders (directories) and plain text files.

---

## Story

a client called
local research project
had been using webapp AI with manual copy-pasta style

i recommended using desktop apps
client didn't know
then we walked through together

the setup then asked about computer use and permissions
client asked enthusiastically about how to securely set this up.

this was the part that i warned this client, and every beginner, ... to not step in if you do not feel ready.
today, felt like my client was ready.

i repeated the risks, and safety practices.
verified gaps on the client's technical literacy.
and slowly walked through a few potential catastrophic events —
these may still happen even with good security practices.
reversibility is the key.

verified acceptable risks, and training gaps.
and here
born to this lab

basic local version control setup with `git`
in this lab, we will walk through a simple, secure setup for a local project with version control functionalities from `git`. this will give any project full reversibility and change control if executed correctly.

note that we will not dive into more advanced techniques such as branching, or github-remote connection.
the purpose of this lab is only to introduce local control on a single-branch dynamic.

---

## Narrative

assume user with terminal CLI, Linux or macOS.
we will create a new project folder,
create a file `testfile-1.txt`,
then commit to version `v1`.

next, assuming that there are changes to a new version,
we will plant the new version with two verification FLAGs: a change in `testfile-1.txt` and a newly created `testfile-2.txt`.
then, this version will be committed as version `v2`.

last, you will learn how to revert to different versions,
and compare them,
then return to the most recent version.

---

## STEPs

### 0: install git on terminal

- [ ] open terminal
- [ ] `git --version`
	if you don't have `git` installed on your system, you will get an error message (or an install prompt on macOS). continue:
	- [ ] ask AI `how to install git on linux, macOS terminal cli` and follow, or
	- [ ] (for Linux) `sudo apt update && sudo apt install -y git`
	- [ ] (for macOS) `xcode-select --install`
	- [ ] (also for macOS if using `homebrew`) `brew update && brew install git`
- [ ] `git --version`
	confirm installation success
- [ ] run these with your info
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 1: git init local project

- [ ] `mkdir -p test-project && cd test-project`
	create local project folder, and get inside
- [ ] `ls -la`
	note a clean folder
- [ ] `git status`
	note error message `"fatal: not a git repository (or any of the parent directories): .git"`
- [ ] `git init`
	initialize this location as your root of the git-project folder
- [ ] `git status`
	note the message `"No commits yet"`
- [ ] `pwd && ls -la`
	note the current path to this location, this is the git-project root. also, note the `.git` folder — this keeps records of any local `git commit` (coming up in next steps) for version/commit control and tracking; lose this folder, and you will lose all local version records.

### 2: project change to v1

- [ ] `echo "this is testfile-1 version1." > testfile-1.txt`
- [ ] `cat testfile-1.txt`
- [ ] `ls -la`
	verify that `testfile-1.txt` was created with the message.

### 3: staging and commit v1

- [ ] `git status`
	this command overviews file changes between the current commit version (without `testfile-1.txt` in step 1) vs the current working version (with `testfile-1.txt`).
- [ ] `git add testfile-1.txt`
	this command adds `testfile-1.txt` to staging
- [ ] `git status`
	note the label `new file` for files in staging
- [ ] `git commit -m 'v1'`
	this command commits the staging area to a new local version. note also that this moves you to a new current commit version, with a new commitID. this will be our first time getting a commitID — continue with the next command
- [ ] `git log`
	this command shows logs of local commit versions. take note of the commitID looking something like this: `5ac06cc3f27a28a5cd28b78cada3281644f8ecc3`
- [ ] `git status`
	note the message of current project status

### 4: project changes to v2

- [ ] `echo "this is testfile-2 version1." > testfile-2.txt && cat testfile-2.txt`
	create `testfile-2.txt`
- [ ] `echo "more text" >> testfile-1.txt && cat testfile-1.txt`
	modify `testfile-1.txt`
- [ ] `ls -la`
	note the current project contents with 2 files and the `.git` folder

### 5: view changes

- [ ] `git status`
	note from the message. you should see i) in `"Changes not staged for commit:"` section -> `modified: testfile-1.txt` and ii) in `"Untracked files:"` section -> `testfile-2.txt`
- [ ] `git diff testfile-1.txt`
	this command compares changes on the file.

### 6: staging and commit v2

- [ ] `git add . && git commit -m 'v2'`
	this command adds ALL changes to staging, and commits to a new version
- [ ] `git log`
	verify that you are now at a new commit version, with a new commitID.

### 7: compare commit versions

- [ ] `git log`
	note both commitIDs. you may truncate to 7 characters, e.g., `5ac06cc3f27a28a5cd28b78cada3281644f8ecc3` -> `5ac06cc`
- [ ] `git diff [commitID-v1] [commitID-v2]`
	note the change report

### 8: change version

- [ ] `git status`
	verify there are no uncommitted changes left in the current working version. if there are changes, commit this current working version before switching to a different version. this will help keep a clean process when returning to this current working version.
- [ ] `git branch`
	note your current branch name, likely `master` or `main`. this branch name will be our returning point in case we get lost.
- [ ] `git checkout [commitID-v1]`
	this command checks out a different version.
- [ ] `ls -la && cat testfile-1.txt`
	verify that you are now back in the `v1` version; only `testfile-1.txt` is in the project folder, and the content inside reflects the first version of the file.
- [ ] `git log`
	verify that you are on the `v1` version, and you can only see one version in the commit log. did you lose `commitID-v2`?
- [ ] `git reflog`
	this command lists all recent version movements in the past. can you find `commitID-v2`?
- [ ] `git checkout [branchName]`
	this command returns you to the most recent working version *(recommended — puts you back on your active branch)*, or if you want a specific commitID: `git checkout [commitID-v2]`
- [ ] `ls -la && git log && cat testfile-1.txt`
	verify that you have a safe return.

---

## Summary

Use the questions below to verify each learning objective:

1. **Objective 1 — Repository & `.git` folder:**  
   *Question:* What happens if you run `git status` before `git init`, and what happens if someone accidentally deletes the hidden `.git` folder?  
   *Takeaway:* Git only tracks a folder after `git init` creates `.git`. That hidden `.git` folder holds your entire local version history — protect it, because deleting it erases your ability to roll back.

2. **Objective 2 — Tracking & Committing (`status` → `add` → `commit`):**  
   *Question:* Why does Git separate `git add` (staging) from `git commit` (saving), and how does `git status` show the difference between a brand-new file and an edited file?  
   *Takeaway:* `git status` is your radar (`Untracked` = brand new, `modified` = tracked file changed). Staging (`git add`) lets you choose exactly what goes into a snapshot before `git commit -m` locks it in with a unique commitID.

3. **Objective 3 — Inspecting & Comparing (`diff` & `log`):**  
   *Question:* How can you inspect exact line-by-line changes before committing, or compare two saved versions like `v1` and `v2` later?  
   *Takeaway:* `git diff <file>` shows unsaved edits in your working folder, while `git log` gives you the commitIDs needed to run `git diff [commitID-v1] [commitID-v2]` and audit what changed between any two snapshots.

4. **Objective 4 — Safe Version Navigation (`checkout` & `reflog`):**  
   *Question:* When you checked out `v1` and ran `git log`, `v2` disappeared from the log — was it actually deleted? How do you safely return to the present?  
   *Takeaway:* Nothing was lost. `git log` only shows history up to your current position; `git reflog` reveals every recent commit movement, and `git checkout [branchName]` cleanly returns you to your latest working branch.

### Extra Self-Learning Questions

- What happens if you edit and commit files while checked out on an older commitID (detached HEAD) instead of on your main branch?
- Why can running `git add .` blindly be risky in a real project (for example, if a folder contains private API keys, passwords, or huge temporary files), and how does a `.gitignore` file solve this?
- If an AI desktop agent accidentally modifies or deletes a file *before* you commit, which Git command restores that single file back to the last commit?
- What is the difference between keeping a local Git repository on your laptop vs. pushing it to a remote service like GitHub — and what happens if your laptop hardware fails?
