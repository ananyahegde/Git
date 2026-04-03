# 4. Simulating and Resolving Merge Conflicts

- <b> creating branches and making changes</b>

    Initialize a local git repo:
    ```bash
    git init
    ```

    create a `hello.py` and write a simple greet function.
    ```bash
    touch hello.py
    nano hello.py
    ```

    Right now, `hello.py` has this -
    ```python
    def greet(name):
        return f"Hello, {name}"

    greet_nick = greet("Nick")
    print(greet_nick)
    ```

    add `hello.py` to staging area and commit.
    ```bash
    git add hello.py
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) 1036e84] initial commit
     1 file changed, 5 insertions(+)
     create mode 100644 hello.py
    ```

    Now create two branches from this same commit.
    ```bash
    git branch first
    git branch second
    ```

    Switch to `first` branch and modify `hello.py`.
    ```bash
    git switch first
    nvim hello.py
    ```

    `hello.py` on the `first` branch looks like this now -
    ```python
    def greet(name):
        return f"Hello, {name}, how are you today?"

    greet_tom = greet("Tom")
    print(greet_tom)
    ```

    add and commit.
    ```bash
    git add hello.py
    git commit -m "changes in the first branch"
    ```

    output:
    ```
    [first 8f2e8ca] changes in the first branch
     1 file changed, 3 insertions(+), 3 deletions(-)
    ```

    Now switch to `second` branch and modify `hello.py` differently.
    ```bash
    git switch second
    nvim hello.py
    ```

    `hello.py` on the `second` branch looks like this now -
    ```python
    def greet(name):
        return f"Hey {name}, What's up?"

    greet_dave = greet("Dave")
    print(greet_dave)
    ```

    add and commit.
    ```bash
    git add hello.py
    git commit -m "changes in the second branch"
    ```

    output:
    ```
    [second 4017011] changes in the second branch
     1 file changed, 3 insertions(+), 3 deletions(-)
    ```
    <br>

- <b>Merging and observing the conflict</b>

    Switch back to `master` and merge `first` branch first.
    ```bash
    git switch master
    git merge first
    ```

    output:
    ```
    Updating 1036e84..8f2e8ca
    Fast-forward
     hello.py | 6 +++---
     1 file changed, 3 insertions(+), 3 deletions(-)
    ```

    The first merge will happen without any conflicts. Now try to merge the `second` branch.
    ```bash
    git merge -m "merge second branch" second
    ```

    output:
    ```
    Auto-merging hello.py
    CONFLICT (content): Merge conflict in hello.py
    Automatic merge failed; fix conflicts and then commit the result.
    ```

    The conflict happens here because both branches modified the same lines in `hello.py`. Git doesn't know which version to keep.

    check `hello.py` now -
    ```bash
    cat hello.py
    ```

    output:
    ```
    def greet(name):
    <<<<<<< HEAD
        return f"Hello, {name}, how are you today?"

    greet_tom = greet("Tom")
    print(greet_tom)
    =======
        return f"Hey {name}, What's up?"

    greet_dave = greet("Dave")
    print(greet_dave)
    >>>>>>> second
    ```

    Everything between `<<<<<<< HEAD` and `=======` is what's on `master` (from the first branch merge). Everything between `=======` and `>>>>>>> second` is what's coming in from `second`.
    <br>

- <b>Using git status and git diff to identify the conflict</b>

    ```bash
    git status
    ```

    output:
    ```
    On branch master
    You have unmerged paths.
      (fix conflicts and run "git commit")
      (use "git merge --abort" to abort the merge)

    Unmerged paths:
      (use "git add <file>..." to mark resolution)
        both modified:   hello.py

    no changes added to commit (use "git add" and/or "git commit -a")
    ```

    `git status` tells us that `hello.py` is "both modified" - meaning both branches touched it and it's unresolved.

    ```bash
    git diff
    ```

    output:
    ```
    diff --cc hello.py
    index ecbbc96,4980240..0000000
    --- a/hello.py
    +++ b/hello.py
    @@@ -1,5 -1,5 +1,12 @@@
      def greet(name):
    ++<<<<<<< HEAD
     +    return f"Hello, {name}, how are you today?"
     +
     +greet_tom = greet("Tom")
     +print(greet_tom)
    ++=======
    +     return f"Hey {name}, What's up?"
    + 
    + greet_dave = greet("Dave")
    + print(greet_dave)
    ++>>>>>>> second
    ```

    `git diff` shows both conflicting versions side by side, which helps in deciding what to keep.
    <br>

- <b>Resolving the conflict manually</b>

    Open `hello.py` and manually edit the source code:
    ```bash
    nano hello.py
    ```

    After resolving, `hello.py` looks like this -
    ```python
    def greet(name):
        return f"Hello, {name}, how are you today?"

    greet_dave = greet("Dave")
    print(greet_dave)
    ```

    Now add and commit.
    ```bash
    git add hello.py
    git commit
    ```

    output:
    ```
    [master 00305e0] merge second branch
    ```

    check the commit history:
    ```bash
    git log
    ```

    output:
    ```
    commit 00305e0ab5597321e5c6af2e11535b66f6754d77 (HEAD -> master)
    Merge: 8f2e8ca 4017011
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 19:28:01 2026 +0530

        merge second branch

    commit 4017011aa473e0742af66f70001491f8ebb6334f (second)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 19:18:05 2026 +0530

        changes in the second branch

    commit 8f2e8ca9d9d4e902bdaca9734059854d9bb89193 (first)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 19:16:52 2026 +0530

        changes in the first branch

    commit 1036e84fd4593da10433d4852a77faffcc342293
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Fri Apr 3 19:13:58 2026 +0530

        initial commit
    ```
