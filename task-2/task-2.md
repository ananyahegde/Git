# 2. Using .gitignore and Tracking Files

Create some `.tmp` files, `.log` files and node_modules[1](https://expressjs.com/en/starter/installing.html).

```bash
touch cache_dump.tmp proc_4892.tmp app_2026-04-03.log sys_events.log
npm init
npm install express
```

Create some source files.
```bash
touch app.py server.py
```

- <b> Set up a .gitignore file to exclude certain files or directories. </b>

    Initialize git repository locally:
    ```bash
    git init
    ```

    check the status:
    ```bash
    git status
    ```

    output: 
    ```
    On branch master

    No commits yet

    Untracked files:
      (use "git add <file>..." to include in what will be committed)
        .gitignore
        app.py
        app_2026-04-03.log
        cache_dump.tmp
        node_modules/
        package-lock.json
        package.json
        proc_4892.tmp
        server.py
        sys_events.log

    nothing added to commit but untracked files present (use "git add" to track)
    ```

    git lists `.tmp` & `.log` files and `node_modules/` too. Usually we exclude them from git.
    To make git ignore these files, create a `.gitignore` file:

    ```bash
    touch .gitignore
    ```

    Put this inside `.gitignore`:
    ```
    *.tmp
    *.log
    node_modules/
    ```

    Save and Exit. 
    <br>

- <b>Verify that ignored files are not tracked by Git. </b>
    
    Check the status once again.

    ```bash
    git status
    ```

    output:
    ```
    On branch master

    No commits yet

    Untracked files:
      (use "git add <file>..." to include in what will be committed)
        .gitignore
        app.py
        package-lock.json
        package.json
        server.py

    nothing added to commit but untracked files present (use "git add" to track)
    ```

    This time git doesn't list the files & directories we specified in the .gitignore file, i.e., `.tmp` & `.log` files and `node_modules/` directory.

