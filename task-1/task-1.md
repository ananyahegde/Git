# 1. Initialize, Commit, and Branch Basics

- <b> Initialize a new Git repository </b>

    Command: 
    ```bash
    git init
    ```

    Result: 
    ```
    hint: Using 'master' as the name for the initial branch. This default branch name
    hint: is subject to change. To configure the initial branch name to use in all
    hint: of your new repositories, which will suppress this warning, call:
    hint: 
    hint: 	git config --global init.defaultBranch <name>
    hint: 
    hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
    hint: 'development'. The just-created branch can be renamed via this command:
    hint: 
    hint: 	git branch -m <name>
    Initialized empty Git repository in /home/ayla/Desktop/W/git_practice/.git/
    ```

    Explanation: 
    The above creates a local `.git` directory which git uses to track files (You can inspect it using `ls -a`).
    <br>

- <b>Create a few files and commit them. </b>

    Create two files `sample.txt` and `greetings.py`:
    ```bash
    touch sample.txt hello.py
    ```

    Write something to `sample.txt`:
    ```
    This is a sample txt file.
    ```

    Put some code in greetings.py: 
    ```python
    def greetings(name):
      return f"Hello {name}!"
      
    print(greetings(input("What's your name?: ")))
    ```

    Check the status by running the command -
    ```bash
    git status
    ```

    Output: 
    ```
    On branch master

    No commits yet

    Untracked files:
      (use "git add <file>..." to include in what will be committed)
        greetings.py
        sample.txt

    nothing added to commit but untracked files present (use "git add" to track)
    ```

    Add the files to staging area: 
    ```bash
    git add sample.txt greetings.py
    ```

    Run `git status` again to check what has changed. the output will be: 
    ```
    On branch master

    No commits yet

    Changes to be committed:
      (use "git rm --cached <file>..." to unstage)
        new file:   greetings.py
        new file:   sample.txt
    ```
    Commit the files to git with a commit message:
    ```bash
    git commit -m "initial commit"
    ```

    ```
    [master (root-commit) b1a5633] initial commit
     2 files changed, 5 insertions(+)
     create mode 100644 greetings.py
     create mode 100644 sample.txt
    ```
    
    Check the status and logs: 
    ```bash
    git status
    ```

    output: 
    ```
    On branch master
    nothing to commit, working tree clean
    ```

    ```bash
    git log
    ```

    output: 
    ```
    commit b1a5633bbcf3905f7154186714b28671c61e851c (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 10:58:45 2026 +0530

        initial commit
    ```
    <br>

- <b>Create a new branch, make changes, and merge it back to the main branch. </b>
    
    Check the current branch:
    ```bash
    git branch
    ```

    output: 
    ```
    * master
    ```

    Create a new branch `test` and switch to `test` branch
    ```bash
    git branch test
    git switch test
    ```

    output: 
    ```
    Switched to branch 'test'
    ```

    Verify we're on `test` branch by running `git branch`. the output looks like: 
    ```
      master
    * test
    ```
    The star with green highlight indicates we are indeed on `test` branch.

    Make some changes to the files. 
    Stage the files and commit them in the `test` branch.     
    ```
    git add .
    git commit -m "changes made on test branch"
    ```
    
    output:
    ```
    [test 3a090f6] changes made on test branch
    2 files changed, 4 insertions(+), 3 deletions(-)
    ```

    Check the log for commit history.
    ```bash
    git log
    ```

    output: 
    ```
    commit 3a090f6380c48c6ec811e4b271d625f1cf7e7c53 (HEAD -> test)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 11:11:30 2026 +0530

        changes made on test branch

    commit b1a5633bbcf3905f7154186714b28671c61e851c (master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 10:58:45 2026 +0530

        initial commit
    ```

    Switch to main branch by:
    ```bash
    git switch master
    ```

    And check the commit history: 
    ```bash
    git log
    ```

    output:
    ```
    commit b1a5633bbcf3905f7154186714b28671c61e851c (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 10:58:45 2026 +0530

        initial commit
    ```

    The commit history doesn't have the commit we made in `test` branch. This is expected behaviour.
    In order to have the changes we made in `test` branch we have to merge those changes.
    ```bash
    git merge -m "merging test branch into master" test
    ```

    output: 
    ```
    Updating b1a5633..3a090f6
    Fast-forward (no commit created; -m option ignored)
     greetings.py | 6 +++---
     sample.txt   | 1 +
     2 files changed, 4 insertions(+), 3 deletions(-)
    ```
    
    Check the commit history to verify the commit on the `test` branch:
    ```bash
    git log
    ```

    output: 
    ```
    commit 3a090f6380c48c6ec811e4b271d625f1cf7e7c53 (HEAD -> master, test)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 11:11:30 2026 +0530

        changes made on test branch

    commit b1a5633bbcf3905f7154186714b28671c61e851c
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 10:58:45 2026 +0530

        initial commit
    ```
