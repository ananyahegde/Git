# 9. Working with Remote Repositories and Collaboration

Note: the remote repo can be found [here](https://github.com/ananyahegde/Car-Fleet).

- <b>Setup</b>

    Initialize a local git repo and create `car_fleet.py`.
    ```bash
    git init
    nano car_fleet.py
    git add car_fleet.py
    git commit -m "add car_fleet.py"
    ```

    output:
    ```
    [master (root-commit) 4f99f41] add car_fleet.py
     1 file changed, 18 insertions(+)
     create mode 100644 car_fleet.py
    ```

    Add a `README.md` and commit.
    ```bash
    nano README.md
    git add README.md
    git commit -m "add README.md"
    ```

    output:
    ```
    [master 9965113] add README.md
     1 file changed, 1 insertion(+)
     create mode 100644 README.md
    ```
    <br>

- <b>Pushing to GitHub</b>

    Add the remote, rename the branch to `main`, and push.
    ```bash
    git remote add origin https://github.com/ananyahegde/Car-Fleet.git
    git branch -M main
    git push -u origin main
    ```

    output:
    ```
    Enumerating objects: 6, done.
    Counting objects: 100% (6/6), done.
    Delta compression using up to 12 threads
    Compressing objects: 100% (4/4), done.
    Writing objects: 100% (6/6), 720 bytes | 720.00 KiB/s, done.
    Total 6 (delta 0), reused 0 (delta 0), pack-reused 0
    To https://github.com/ananyahegde/Car-Fleet.git
     * [new branch]      main -> main
    branch 'main' set up to track 'origin/main'.
    ```
    <br>

- <b>Working on the experiment branch</b>

    Create an `experiment` branch and switch to it.
    ```bash
    git branch experiment
    git checkout experiment
    ```

    Add type hints and a docstring to `car_fleet.py`.
    ```bash
    nano car_fleet.py
    git add car_fleet.py
    git commit -m "add type hints and doc string"
    ```

    output:
    ```
    [experiment 6c1c580] add type hints and doc string
     1 file changed, 4 insertions(+)
    ```

    Add a `_time_to_target` helper method.
    ```bash
    nano car_fleet.py
    git add car_fleet.py
    git commit -m "add _time_to_target helper method"
    ```

    output:
    ```
    [experiment 68718d4] add _time_to_target helper method
     1 file changed, 4 insertions(+), 1 deletion(-)
    ```

    Push the `experiment` branch to GitHub.
    ```bash
    git push origin experiment
    ```

    output:
    ```
    Enumerating objects: 8, done.
    Counting objects: 100% (8/8), done.
    Compressing objects: 100% (6/6), done.
    Writing objects: 100% (6/6), 818 bytes | 818.00 KiB/s, done.
    Total 6 (delta 2), reused 0 (delta 0), pack-reused 0
    remote: Create a pull request for 'experiment' on GitHub by visiting:
         https://github.com/ananyahegde/Car-Fleet/pull/new/experiment
    To https://github.com/ananyahegde/Car-Fleet.git
     * [new branch]      experiment -> experiment
    ```
    <br>

- <b>Opening and merging a Pull Request on GitHub</b>

    On GitHub, go to the **Pull Requests** tab → **New Pull Request** → set base as `main` and compare as `experiment` → **Create Pull Request** and write a description.

    After the PR is created, review the commits by clicking on them in the PR tab. Once satisfied, do **Squash and Merge** (Whatever suits, you can also do merge or rebase and merge) → write a merge commit message → **Merge**.

    The two commits from `experiment` get squashed into one clean commit on `main`.
    <br>

- <b>Pulling the merged changes locally</b>

    Switch to `main` and pull the changes down.
    ```bash
    git switch main
    git pull
    ```

    output:
    ```
    Updating 9965113..e92b8a5
    Fast-forward
     car_fleet.py | 9 ++++++++-
     1 file changed, 8 insertions(+), 1 deletion(-)
    ```

    check the log - the squashed merge commit is now on local `main`.
    ```bash
    git log
    ```

    output:
    ```
    commit e92b8a5c97d57ba8ca2803a34867e8b285655aa6 (HEAD -> main, origin/main)
    Author: Unique_ <ananyahegde533@gmail.com>
    Date:   Sun Apr 5 19:58:31 2026 +0530

        merge experiment branch into main

        * add type hints and doc string

        * add _time_to_target helper method

    commit 9965113997c450889cc6bfc883dfb45124833516
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sun Apr 5 19:20:40 2026 +0530

        add README.md

    commit 4f99f413a77f4d535dd871d8a801917fff4e7bfd
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sun Apr 5 19:19:51 2026 +0530

        add car_fleet.py
    ```

    Local `main` is now in sync with `origin/main`.
