# 3. Undoing Changes and Reverting Commits
- <b> Using `git checkout` </b>
    
    Intialize a local git repo: 
    ```bash
    git init
    ```
    
    create a sample.txt and write some lines.
    ```bash
    nano sample.txt
    ```
    Exit and save.

    Right now, the `sample.txt` has this -
    ```
    This is a sample txt file.
    ```

    add the `sample.txt` to staging area and commit.
    ```bash
    git add sample.txt
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) c00479e] initial commit
     1 file changed, 1 insertion(+)
     create mode 100644 sample.txt
    ```
    
    Modify the `sample.txt` by appending 'This is some changes made in version 1.0' and commit.
    ```bash
    git add sample.txt
    git commit -m "version 1.0"
    ```

    Modify the `sample.txt` again by appending the line 'This is some changes made in version 2.0' and commit.
    ```
    git add sample.txt
    git commit -m "version 2.0"
    ```

    Use `git log` to check the commit history: 
    ```bash
    commit d7a1ff1bdb332eb7f4b192d4a7c2821e69e93edb (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 15:28:37 2026 +0530

        version 2.0

    commit 2365f5b8fe82d7c0ca0c32a41700832102f3965d
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 15:26:35 2026 +0530

        version 1.0

    commit c00479ebf4b2f138361f8d3439a43acca094e136
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 15:25:46 2026 +0530

        initial commit
    ```

    Now use `git checkout` to revert the `sample.txt` by specifying commit hash and filename:
    ```bash
    git checkout 2365 sample.txt
    ```

    Verify that `sample.txt` is reverted to version 1.0 by checking the content:
    ```bash
    cat sample.txt
    ```

    output:
    ```
    This is a sample txt file.
    This is some changes made in version 1.0
    ```
    <br>

- <b>Using `git restore`</b> <br>
    
    Note: delete all the files created earlier, including .git/ directory for convinience.

    Intialize a local git repo: 
    ```bash
    git init
    ```
    
    create a sample.txt and write some lines - 'This is sample.txt file'.
    ```bash
    nano sample.txt
    ```
    Exit and save.

    add the `sample.txt` to staging area and commit.
    ```bash
    git add sample.txt
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) eb029f9] initial commit
     1 file changed, 1 insertion(+)
     create mode 100644 sample.txt
    ```
    
    Make some changes in the working directory. Add a new line 'some changes'. <br>
    ```bash
    nano sample.txt
    cat sample.txt
    ```

    output:
    ```
    This is sample.txt file.
    Some new changes.
    ```

    Now, `git restore sample.txt` will discard all the new changes in the working directory and restore it to the last commit: 

    ```bash
    git restore sample.txt
    cat sample.txt
    ```
    
    output:
    ```
    This is sample.txt file.
    ```

    Make some changes to `sample.txt` again and add to staging area. Check the status:
    ```bash
    nano sample.txt
    git add sample.txt
    git status
    ```

    output: 
    ```
    On branch master
    Changes to be committed:
    (use "git restore --staged <file>..." to unstage)
        modified:   sample.txt
    ```
    
    `git restore --staged sample.txt` will unstage the `sample.txt` but working directory remains same.
    ```bash
    git restore --staged sample.txt
    cat sample.txt
    ```

    output:
    ```
    This is sample.txt file.
    Some more changes.
    ```

    We can unstage the staged file and restore the working tree to last commit by combining `--staged` and `--worktree` flags:
    ```bash
    git restore --staged --worktree <file>
    ```
    
    By specifying a commit hash, we can restore a file from specific commit.
    To do this, modify the file and make a new commit:
    ```bash
    git commit -m "some changes" -i sample.txt
    git log
    ```

    output:
    ```
    commit 859df0251398f100646979db81a24b666381adf2 (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 16:12:29 2026 +0530

        some changes

    commit eb029f989f74bf6993d67054fef81c57422605c1
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 15:58:32 2026 +0530

        initial commit
    ```
    
    restore the `sample.txt` back to the first commit by:
    ```bash
    git restore --source=eb02 sample.txt
    ```
    
    Check the `sample.txt`
    ```bash
    cat sample.txt
    ```

    output:
    ```
    This is sample.txt file.
    ```
    <br>
    
- <b> Using `git revert` </b> <br>
    Note: delete all the files created earlier, including .git/ directory for convinience.

    Intialize a local git repo: 
    ```bash
    git init
    ```
    
    create a sample.txt and write some lines - 'This is sample.txt file'.
    ```bash
    nano sample.txt
    ```
    Exit and save.

    add the `sample.txt` to staging area and commit.
    ```bash
    git add sample.txt
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) b14a09d] initial commit
     1 file changed, 1 insertion(+)
     create mode 100644 sample.txt
    ```
    
    Make some changes in the working directory. Add a new line 'some changes'. <br>
    ```bash
    nano sample.txt
    cat sample.txt
    ```

    output:
    ```
    This is sample.txt file.
    Some new changes.
    ```
    
    Commit the changes.
    ```bash
    git commit -m "version 1.0" -i sample.txt
    ```

    output: 
    ```
    [master 1d17548] version 1.0
     1 file changed, 1 insertion(+)
    ```
    
    check the commit history:
    ```bash
    git log
    ```

    output:
    ```
    commit 1d1754819c92e1ff45288fe343ef5cae32ff5b49 (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:36:30 2026 +0530

        version 1.0

    commit b14a09d4f7a832a6a0c0957c6ae9dc33b9f78424
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:35:58 2026 +0530

        initial commit
    ```

    Now to revert the second commit we can do:

    ```bash
    git revert 1d17
    ```
    where `1d17` is the commit hash or second commit. <br>
    This is open up editor to write the commit message. 
    It creates a new commit that undoes a specified commit.

    Verify it by checking the commit history:
    ```bash
    git log
    ```

    ouptut:
    ```
    commit 7db2c9b0a247cbd25f0c6198a11ba4eb68fd3065 (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:40:15 2026 +0530

        Revert "version 1.0"
        
        This reverts commit 1d1754819c92e1ff45288fe343ef5cae32ff5b49.

    commit 1d1754819c92e1ff45288fe343ef5cae32ff5b49
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:36:30 2026 +0530

        version 1.0

    commit b14a09d4f7a832a6a0c0957c6ae9dc33b9f78424
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:35:58 2026 +0530

        initial commit
    ```
    
    check the source file:
    ```bash 
    cat sample.txt
    ```

    which prints:
    ```
    This is sample.txt file.
    ```
    <br>
    
- <b> Using `git reset` </b> <br>
    Note: delete all the files created earlier, including .git/ directory for convinience.

    Intialize a local git repo: 
    ```bash
    git init
    ```
    
    create a sample.txt and write some lines - 'This is sample.txt file'.
    ```bash
    nano sample.txt
    ```
    Exit and save.

    add the `sample.txt` to staging area and commit.
    ```bash
    git add sample.txt
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) 4bf56c1] initial commit
     1 file changed, 1 insertion(+)
     create mode 100644 sample.txt
    ```
    
    Make some changes in the working directory. Add a new line 'some changes'. <br>
    ```bash
    nano sample.txt
    cat sample.txt
    ```

    output:
    ```
    This is sample.txt file.
    Some new changes.
    ```
    
    Commit the changes.
    ```bash
    git commit -m "version 1.0" -i sample.txt
    ```

    output: 
    ```
    [master 4559300] version 1.0
     1 file changed, 1 insertion(+)
    ```
    
    check the commit history:
    ```bash
    git log
    ```

    ```
    commit 4559300c613e6e819d9c68943e4cd0eeda479a65 (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:20:51 2026 +0530

        version 1.0

    commit 4bf56c171f83f710c511574ce6e9883c85896f4b
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:18:51 2026 +0530

        initial commit
    ```

    Now modify the `sample.txt` again. this is the content of the `sample.txt` now: 
    
    ```
    This is sample.txt file.
    Some new changes.
    Some more changes in version 2.0 development.
    ```
    
    add the file to staging area and check the status:
    ```bash
    git add sample.txt
    git status
    ```

    output:
    ```
    On branch master
    Changes to be committed:
      (use "git restore --staged <file>..." to unstage)
        modified:   sample.txt
    ```

    Now to go back to the initial commit, we can do -

    ```bash 
    git reset 4bf5
    ```

    This is move the HEAD to commit with hash `4bf5..` and unstages the staged files. Working directory remains unchanged. <br>
    Verify it by running these commands:

    ```bash
    git log
    ```

    output:
    ```
    commit 4bf56c171f83f710c511574ce6e9883c85896f4b (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 17:18:51 2026 +0530

        initial commit
    ```
    
    ```bash
    git status

    ```
    
    output:
    ```
    On branch master
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
        modified:   sample.txt

    no changes added to commit (use "git add" and/or "git commit -a")
    ```

    ```bash
    cat sample.txt
    ```

     output:
    ```
    This is sample.txt file.
    Some new changes.
    Some more changes in version 2.0 development.
    ```
    <br>

- <b>Explain the differences between these approaches. </b>
    
    - `git checkout` restores a specific version of a file. It is also used for switching the branch.
    - `git restore` - modifies staging area and/or working directory based on the mode.
    - `git revert` creates a commit that reverts back to a previous commit.
    - `git reset` moves the HEAD to a previous commit.

