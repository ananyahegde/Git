# 10. Comprehensive Workflow with Forced Pushes and Recovery

- <b>Setup</b>

    Initialize a local git repo and create `monitor.py` — a simple system health monitor.
    ```bash
    git init
    touch monitor.py
    nano monitor.py
    ```

    `monitor.py` -
    ```python
    import psutil
    import time


    def get_cpu_usage():
        return psutil.cpu_percent(interval=0)


    def get_memory_usage():
        mem = psutil.virtual_memory()
        return mem.percent, mem.avalible


    def get_disk_usage():
        disk = psutil.disk_usage("/")
        return disk.percent


    def check_health(cpu, memory, disk):
        issues = []
        if cpu > 80:
            issues.append("CPU critical")
        if memory > 80:
            issues.append("Memory critical")
        if disk > 90:
            issues.append("Disk critical")
        return issues


    def log_status(cpu, memory, disk, issues):
        timestamp = time.strftime("%Y-%m-%d %H:%M:%S")
        status = "CRITICAL" if issues else "OK"
        print(f"[{timestamp}] CPU: {cpu}% | MEM: {memory}% | DISK: {disk}% | {status}")
        for issue in issues:
            print(f"  ⚠ {issue}")


    def run_monitor(rounds=5):
        for i in range(rounds):
            cpu = get_cpu_usage()
            memory, available = get_memory_usage()
            disk = get_disk_usage()
            issues = check_health(cpu, memory, disk)
            log_status(cpu, memory, disk, issues)
            time.sleep(2)


    run_monitor()
    ```

    add and commit.
    ```bash
    git add monitor.py
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) 6d57a7d] initial commit
     1 file changed, 48 insertions(+)
     create mode 100644 monitor.py
    ```

    Push to GitHub.
    ```bash
    git remote add origin https://github.com/ananyahegde/system-monitor.git
    git branch -M main
    git push -u origin main
    ```

    output:
    ```
    To https://github.com/ananyahegde/system-monitor.git
     * [new branch]      main -> main
    branch 'main' set up to track 'origin/main'.
    ```
    <br>

- <b>bug-fix branch</b>

    Create a `bug-fix` branch. The initial file had two bugs — a typo (`avalible` → `available`) and `interval=0` which gives an unreliable CPU reading.
    ```bash
    git branch bug-fix
    git checkout bug-fix
    ```

    Fix the typo first.
    ```bash
    nano monitor.py
    git add monitor.py
    git commit -m "fix typos"
    ```

    output:
    ```
    [bug-fix d94e5c2] fix typos
     1 file changed, 1 insertion(+), 1 deletion(-)
    ```

    Fix the interval issue (`interval=0` → `interval=1`).
    ```bash
    nano monitor.py
    git add monitor.py
    git commit -m "fix interval issue"
    ```

    output:
    ```
    [bug-fix 95be069] fix interval issue
     1 file changed, 1 insertion(+), 1 deletion(-)
    ```

    Push the branch to GitHub.
    ```bash
    git push origin bug-fix
    ```

    output:
    ```
    To https://github.com/ananyahegde/system-monitor.git
     * [new branch]      bug-fix -> bug-fix
    ```
    <br>

- <b>feature/check-health branch</b>

    Create a new branch off `bug-fix` to add configurable thresholds to `check_health`.
    ```bash
    git branch feature/check-health
    git checkout feature/check-health
    nano monitor.py
    ```

    The change makes thresholds configurable via parameters instead of hardcoded values.
    ```bash
    git add monitor.py
    git commit -m "Feature: Make health thresholds configurable"
    ```

    output:
    ```
    [feature/check-health fbb15ef] Feature: Make health thresholds configurable
     1 file changed, 10 insertions(+), 12 deletions(-)
    ```

    Push the branch to GitHub.
    ```bash
    git push origin feature/check-health
    ```

    output:
    ```
    To https://github.com/ananyahegde/system-monitor.git
     * [new branch]      feature/check-health -> feature/check-health
    ```

    On GitHub, open PRs for both branches and merge them into `main` one by one.
    <br>

- <b> Create PR, review and merge </b>

   In github, go to `Pull Requests` tab and create 2 pull requests for `bug-fix` and `feature/check-health branch` branch. Review and then merge them. 

   Pull this to local using `git pull`, so that local repo is in sync with remote repo:

   ```
   git switch main
   git pull origin main
   ``` 

   ```
   Username for 'https://github.com': ananyahegde
   Password for 'https://ananyahegde@github.com': 
   remote: Enumerating objects: 2, done.
   remote: Counting objects: 100% (2/2), done.
   remote: Compressing objects: 100% (2/2), done.
   remote: Total 2 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
   Unpacking objects: 100% (2/2), 1.75 KiB | 359.00 KiB/s, done.
   From https://github.com/ananyahegde/system-monitor
   * branch            main       -> FETCH_HEAD
      6d57a7d..1f86b8e  main       -> origin/main
   Updating 6d57a7d..1f86b8e
   Fast-forward
   monitor.py | 26 ++++++++++++--------------
   1 file changed, 12 insertions(+), 14 deletions(-)
   ayla@ayla-victus:~/Desktop/W/git_practice$ git status
   On branch main
   Your branch is up to date with 'origin/main'.

   nothing to commit, working tree clean
   ```

   Check the commit history:
   ```
   git log
   ```

   ```
   commit 1f86b8e1b6694aa497ea00d0c0b9019518d3f0d9 (HEAD -> main, origin/main)
   Merge: 9d35c08 fbb15ef
   Author: Unique_ <ananyahegde533@gmail.com>
   Date:   Mon Apr 6 12:06:52 2026 +0530

      Merge pull request #2 from ananyahegde/feature/check-health
      
      Feature: Make health thresholds configurable

   commit 9d35c083b11069e1e5ffd3566219fa9423dc63a9
   Merge: 6d57a7d 95be069
   Author: Unique_ <ananyahegde533@gmail.com>
   Date:   Mon Apr 6 12:05:59 2026 +0530

      Merge pull request #1 from ananyahegde/bug-fix
      
      Bug fix

   commit fbb15ef2f7a3553b3b533323c2b780cce88a1eae (origin/feature/check-health, feature/check-health)
   Author: ananyahegde <ananyahegde533@gmail.com>
   Date:   Mon Apr 6 12:03:17 2026 +0530

      Feature: Make health thresholds configurable

   commit 95be06960bc7dfafe7665e90e4f07c23161aeacd
   Author: ananyahegde <ananyahegde533@gmail.com>
   Date:   Mon Apr 6 11:55:40 2026 +0530

      fix interval issue

   commit d94e5c2a42953b49cb3ddef8a290cbd7d04795d0
   Author: ananyahegde <ananyahegde533@gmail.com>
   Date:   Mon Apr 6 11:54:48 2026 +0530

      fix typos

   commit 6d57a7d543f930be56b495fb3c57e6d2cac2045d
   Author: ananyahegde <ananyahegde533@gmail.com>
   Date:   Mon Apr 6 11:53:09 2026 +0530

      initial commit
   ```

   The `main` branch is up to date with the remote branch.

- <b>Interactive rebase and force push on bug-fix</b>

    Switch back to `bug-fix`. The two commits ("fix typos" and "fix interval issue") are small and related — squash them into one with interactive rebase.
    ```bash
    git switch bug-fix
    git rebase -i HEAD~2
    ```

    After squashing in the editor:
    ```bash
    git log
    ```

    output:
    ```
    commit c6c5eb1c2793e12f74de44c09d888ce4c11f659c (HEAD -> bug-fix)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Mon Apr 6 11:54:48 2026 +0530

        fix a typo and fix issue with interval variable

    commit 6d57a7d543f930be56b495fb3c57e6d2cac2045d (origin/main, main)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Mon Apr 6 11:53:09 2026 +0530

        initial commit
    ```

    Since the history was rewritten, a regular push gets rejected.
    ```bash
    git push origin bug-fix
    ```

    output:
    ```
    ! [rejected]        bug-fix -> bug-fix (non-fast-forward)
    error: failed to push some refs to 'https://github.com/ananyahegde/system-monitor.git'
    ```

    A force push is needed here since the rebase rewrote the commit hashes.
    ```bash
    git push --force origin bug-fix
    ```

    output:
    ```
    To https://github.com/ananyahegde/system-monitor.git
     + 95be069...c6c5eb1 bug-fix -> bug-fix (forced update)
    ```

    The `(forced update)` confirms the remote history was overwritten with the squashed commit.
    
    Check the commit history of `bug-fix` branch on github to verify the forced push. The history should be rewritten with squashed commit.  

    <br>
   

- <b>Recovering lost commits with git reflog</b>

    The force push overwrote the two original commits (`fix typos` and `fix interval issue`) on the remote. They're no longer reachable from any branch — but they're not gone. `git reflog` keeps a local record of every HEAD movement.
    ```bash
    git reflog
    ```

    output:
    ```
    c6c5eb1 (HEAD -> bug-fix, origin/bug-fix) HEAD@{0}: checkout: moving from main to bug-fix
    ...
    c6c5eb1 HEAD@{4}: rebase (squash): fix a typo and fix issue with interval variable
    d94e5c2 HEAD@{5}: rebase (start): checkout HEAD~2
    95be069 HEAD@{6}: checkout: moving from main to bug-fix
    ...
    95be069 HEAD@{14}: commit: fix interval issue
    d94e5c2 HEAD@{15}: commit: fix typos
    6d57a7d HEAD@{17}: commit (initial): initial commit
    ```

    The original commit `95be069` (fix interval issue) is still visible in the reflog. Create a new branch from it to recover the lost commits.
    ```bash
    git checkout -b recover-bug-fix 95be069
    ```

    output:
    ```
    Switched to a new branch 'recover-bug-fix'
    ```

    ```bash
    git log
    ```

    output:
    ```
    commit 95be06960bc7dfafe7665e90e4f07c23161aeacd (HEAD -> recover-bug-fix)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Mon Apr 6 11:55:40 2026 +0530

        fix interval issue

    commit d94e5c2a42953b49cb3ddef8a290cbd7d04795d0
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Mon Apr 6 11:54:48 2026 +0530

        fix typos

    commit 6d57a7d543f930be56b495fb3c57e6d2cac2045d
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Mon Apr 6 11:53:09 2026 +0530

        initial commit
    ```

    As we can see, the original commits we've squashed together are recovered.

- <b> how and why forced pushes should be handled with care, and how git reflog can be a lifesaver. </b>
   
   Force pushes are dangerous precisely because they rewrite the commit history. This can cause a mayhem. Other people would've pulled those commits locally, and now their local branch is out of sync.They can no longer push or pull normally. That is why force pushing  to `main` is should always be avoided. Force pushes should only be made on feature branches that nobody else is working on. 

   In cases where you do need to force push, `git reflog` comes as a safety net. They keep track of HEAD movements (commits, checkouts, etc) and with the hash, you can recover any commit with `git checkout -b` which just creates a new branch from that commit. What you do after depends - you can just look at the code and delete it, or merge with main if needed. 

- <b> best practices for collaborating with teams when rewriting history and using force
pushes. </b>

    - Force pushes are okay and causes little harm on personal branches. 
    - You may need to do force push if you accidentaly pushed sensitive information (e.g., API key), so it cannot be seen anywhere in the history.
    - Notify and agree among fellow developers when doing forced push.
    - Keep tools (e.g., `git reflog`) to recover commits, in case if it was a mistake.
   
   
