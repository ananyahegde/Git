# 5. Interactive Rebasing for Clean Commit History

- <b>Setup</b>

    Initialize a local git repo and create `hashset.py` with a basic HashSet implementation.
    ```bash
    git init
    touch hashset.py
    nvim hashset.py
    ```

    Then write this to hashset.py:
    ```
    class Node:
        def __init__(self, val, next=None):
            self.val = val
            self.next = next 
            

    class MyHashSet:
        def __init__(self):
            self.arr = [None] * 10000


        def add(self, key: int) -> None:
            hashed = key % 10000
            node = Node(key)
            
            if self.arr[hashed] is None:
                self.arr[hashed] = node
                return 

            curr = self.arr[hashed]
            while curr:
                if curr.val == key:
                    flag = True
                    break
                if not curr.next:
                    curr.next = node
                    break
                curr = curr.next


        def remove(self, key: int) -> None:
            hashed = key % 10000

            if not self.arr[hashed]:
                return

            if self.arr[hashed].val == key:
                self.arr[hashed] = self.arr[hashed].next 
                return
            
            curr = self.arr[hashed] 
            while curr.next and curr.next.val != key:
                curr = curr.next
            
            if curr.next:
                curr.next = curr.next.next


        def contains(self, key: int) -> bool:
            hashed = key % 10000
            curr = self.arr[hashed]
            
            while curr:
                if curr.val == key:
                    return True
                curr = curr.next
            
            return False

    # Your MyHashSet object will be instantiated and called as such:
    # obj = MyHashSet()
    # obj.add(key)
    # obj.remove(key)
    # param_3 = obj.contains(key)
    ```
    
    add and commit.
    ```bash
    git add hashset.py
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) 59fd9fb] initial commit
     1 file changed, 64 insertions(+)
     create mode 100644 hashset.py
    ```

    Create a `test` branch and switch to it.
    ```bash
    git branch test
    git checkout test
    ```

    output:
    ```
    Switched to branch 'test'
    ```
    <br>

- <b> Making a series of commits on the test branch</b>

    Make some minor changes and commit them one by one.

    For example, change the hash table size from `10000` to `100000`:
    ```bash
    git add hashset.py
    git commit -m "minor changes to hash function"
    ```

    output:
    ```
    [test e7c4bb5] minor changes to hash function
     1 file changed, 3 insertions(+), 3 deletions(-)
    ```

    Then rename variables (`arr` → `hashset`, `hashed` → `hash_idx`):
    ```bash
    git add hashset.py
    git commit -m "rename variable"
    ```

    output:
    ```
    [test 70abbf8] rename variable
     1 file changed, 12 insertions(+), 12 deletions(-)
    ```

    Fix a minor bug:
    ```bash
    git add hashset.py
    git commit -m "fix minor bug"
    ```

    output:
    ```
    [test e299a0c] fix minor bug
     1 file changed, 1 insertion(+), 1 deletion(-)
    ```

    Remove an unused `flag` variable:
    ```bash
    git add hashset.py
    git commit -m "remove unnecessery flag variable"
    ```

    output:
    ```
    [test 0546dd2] remove unnecessery flag variable
     1 file changed, 1 deletion(-)
    ```

    Now major optimization - Refactor to use a prime number as table size for better hash distribution.
    Edit `hashset.py` as following:

    - introduce `self.size = 1009` in the `__init__` function of `MyHashSet`.
    - replace hardcoded `100000` with `self.size`

    Save and commit.
    
    ```bash
    git add hashset.py
    git commit -m "refactor: use prime table size for better hash distribution"
    ```

    output:
    ```
    [test 6a1b1bd] refactor: use prime table size for better hash distribution
     1 file changed, 5 insertions(+), 4 deletions(-)
    ```

    check the commit history:
    ```bash
    git log
    ```

    output:
    ```
    commit 6a1b1bd28de76b187b09c62e8d21dfa3e115c6a3 (HEAD -> test)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:55:20 2026 +0530

        refactor: use prime table size for better hash distribution

    commit 0546dd29c0a273a73c9e5b993907e76e0d6cd74b
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:52:28 2026 +0530

        remove unnecessery flag variable

    commit e299a0c0eeafbc2230ab28e6d7ab6e1f393c2ed1
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:50:50 2026 +0530

        fix minor bug

    commit 70abbf8044c7b35b03c92676a1a67219c3306f88
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:48:43 2026 +0530

        rename variable

    commit e7c4bb5d53f910fc559c01ba42123ed44bdcaac0
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:42:31 2026 +0530

        minor changes to hash function

    commit 59fd9fb24c78a951cca67ef9cf12a4f24176b8d9 (master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:35:08 2026 +0530

        initial commit
    ```
    <br>

- <b>Interactive rebase - squashing commits</b>

    All those small commits (minor changes, rename, bug fix, remove flag) are related and can be squashed into one clean commit. Use `git rebase -i HEAD~5` to squash the last 5 commits.

    ```bash
    git rebase -i HEAD~5
    ```

    This opens up an editor where you can pick, squash, rename commits etc. 
    The editor will have:

    ```
    pick e7c4bb5 minor changes to hash function
    pick 70abbf8 rename variable
    pick e299a0c fix minor bug
    pick 0546dd2 remove unnecessery flag variable
    pick 6a1b1bd refactor: use prime table size for better hash distribution
    ```

    Edit it into:

    ```
    pick e7c4bb5 minor changes to hash function
    s 70abbf8 rename variable
    s e299a0c fix minor bug
    s 0546dd2 remove unnecessery flag variable
    pick 6a1b1bd refactor: use prime table size for better hash distribution
    ```

    This is open yet another editor, for giving commit message for squashing. Delete all 4 commit messages and write:

    ```
    rename variables and refactor hash function
    ```

    After squashing commit messages, the log looks like this:

    ```bash
    git log
    ```

    output:
    ```
    commit ab644c92c5aced3d0bb3a09bbb69f5c3ee8f04b6 (HEAD -> test)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:55:20 2026 +0530

        refactor: use prime table size for better hash distribution

    commit 623e4c7250ff5062ad54d2bf0228574f753340af
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:42:31 2026 +0530

        rename variables and refactor hash function

    commit 59fd9fb24c78a951cca67ef9cf12a4f24176b8d9 (master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:35:08 2026 +0530

        initial commit
    ```

    5 commits are now squashed into 2 clean commits.

- <b> Interactive rebase - reword commit messages </b>

    Now do one more rebase to clean up the commit message of the last commit:
    ```bash
    git rebase -i HEAD~2
    ```

    The editor opened up will have: 
    ```
    pick 623e4c7 use prime table size for better hash distribution
    pick 6a1b1bd refactor: use prime table size for better hash distribution
    ```    

    change from `pick` to `reword` for the commit `6a1b1bd`. Save and Enter. this will open up another editor for updating the commit message of the commit `6a1b1bd`. Give updated commit message and save & exit. 

    output:
    ```
    [detached HEAD dd07900] use prime table size for better hash distribution
    Successfully rebased and updated refs/heads/test.
    ```

    ```bash
    git log
    ```

    output:
    ```
    commit dd07900e7dc3bc22f781ec615aa8fc88ad6bb772 (HEAD -> test)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:55:20 2026 +0530

        use prime table size for better hash distribution

    commit 623e4c7250ff5062ad54d2bf0228574f753340af
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:42:31 2026 +0530

        rename variables and refactor hash function

    commit 59fd9fb24c78a951cca67ef9cf12a4f24176b8d9 (master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:35:08 2026 +0530

        initial commit
    ```
    <br>

- <b>Reordering commits - add README.md</b>

    add a `README.md` and commit it.
    ```bash
    touch README.md
    nvim README.md
    git add README.md
    git commit -m "add README.md"
    ```

    output:
    ```
    [test ed3337a] add README.md
     1 file changed, 1 insertion(+)
     create mode 100644 README.md
    ```

    Now use rebase to reorder - move the README commit before the other two so it comes right after the initial commit.
    ```bash
    git rebase -i HEAD~3
    ```

    After reordering in the editor:
    ```bash
    git log
    ```

    output:
    ```
    commit 8fe0d5d20b543bcc1fc4db5aceec888f26887bb5 (HEAD -> test)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:55:20 2026 +0530

        use prime table size for better hash distribution

    commit ae0c2eaa5a6c07a724c9a42d00558d2c935121bc
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:42:31 2026 +0530

        rename variables and refactor hash function

    commit ac0d351bd41fe5e66609ba032b08b7ff2a7b2c7f
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 11:15:23 2026 +0530

        add README.md

    commit 59fd9fb24c78a951cca67ef9cf12a4f24176b8d9 (master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:35:08 2026 +0530

        initial commit
    ```

    README.md commit is now right after the initial commit.
    <br>

- <b>Rebase test onto master and merge</b>

    Rebase `test` onto `master` to make sure it's up to date.
    ```bash
    git rebase master
    ```

    output:
    ```
    Current branch test is up to date.
    ```

    Switch to `master` and merge `test` into it.
    ```bash
    git checkout master
    git merge test
    ```

    output:
    ```
    Updating 59fd9fb..8fe0d5d
    Fast-forward
     README.md  |  1 +
     hashset.py | 26 +++++++++++++-------------
     2 files changed, 14 insertions(+), 13 deletions(-)
     create mode 100644 README.md
    ```

    check the final log:
    ```bash
    git log
    ```

    output:
    ```
    commit 8fe0d5d20b543bcc1fc4db5aceec888f26887bb5 (HEAD -> master, test)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:55:20 2026 +0530

        use prime table size for better hash distribution

    commit ae0c2eaa5a6c07a724c9a42d00558d2c935121bc
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:42:31 2026 +0530

        rename variables and refactor hash function

    commit ac0d351bd41fe5e66609ba032b08b7ff2a7b2c7f
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 11:15:23 2026 +0530

        add README.md

    commit 59fd9fb24c78a951cca67ef9cf12a4f24176b8d9
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 10:35:08 2026 +0530

        initial commit
    ```
