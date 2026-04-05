# 8. Using Git Hooks for Automated Checks

- <b>Setup</b>

    Install `flake8` and `pytest` in the environment.
    ```bash
    python3 -m pip install flake8
    pip install -U pytest
    ```

    Create `orange.py` with a BFS solution for the rotting oranges problem. The file intentionally has some bugs and linting issues to demonstrate the hook.
    ```bash
    touch orange.py
    nano orange.py
    ```

    `orange.py` -
    ```python
    import collections
    from typing import List

    class Solution:
        def orangesRotting(self, grid: List[List[int]]) -> int:
            rows, cols = len(grid), len(grid[0])
            fresh_oranges = 0
            rotten = []
            cnt = 0
            visit = set()
            unused_variable = 42                        # unused variable

            for r in range(rows):
                for c in range(cols):
                    if grid[r][c] == 1:
                        fresh_oranges += 1
                    if grid[r][c] == 2:
                        rotten.append([r, c])

            if not fresh_oranges:
                return 0

            def bfs(rotten):
                nonlocal fresh_oranges, cnt

                q = collections.deque()

                for r, c in rotten:
                    q.append((r, c))
                    visit.add((r, c))

                dirs = [[-1, 0], [1, 0], [0, 1], [0, -1]]

                while q:
                    level_size = len(q)
                    cnt += 1
                    for _ in range(level_size):
                        row, col = q.popleft()

                        for dr, dc in dirs:
                            nr, nc = dr + row, dc + col
                            if (nr in range(rows)) and (nc in range(cols)) and (nr, nc) not in visit and grid[nr][nc] == 1:
                                grid[nr][nc] = 2
                                fresh_oranges -= 1
                                q.append((nr, nc))
                                visit.add((nr, nc))
            bfs(rotten)

            if not fresh_oranges:
                return cnt + 1                          # bug: should be cnt - 1
            else:
                return 1                                # bug: should be -1
    ```

    Create `orange_test.py` -
    ```bash
    touch orange_test.py
    nano orange_test.py
    ```

    `orange_test.py` -
    ```python
    from orange import Solution

    def test_basic_rotting():
        s = Solution()
        grid = [[2,1,1],[1,1,0],[0,1,1]]
        assert s.orangesRotting(grid) == 4      # catches bug 2

    def test_impossible_case():
        s = Solution()
        grid = [[2,1,1],[0,1,1],[1,0,1]]
        assert s.orangesRotting(grid) == -1     # catches bug 3

    def test_no_fresh_oranges():
        s = Solution()
        grid = [[0,2]]
        assert s.orangesRotting(grid) == 0
    ```   

    Create a `.flake8` config to ignore the line-too-long rule and exclude cache directories.
    ```bash
    nano .flake8
    ```

    `.flake8` -
    ```
    [flake8]
    ignore = E501
    exclude = __pycache__, .pytest_cache
    ```

    Create `.gitignore` to keep cache folders out of the repo.
    ```bash
    nano .gitignore
    ```

    `.gitignore` -
    ```
    __pycache__/
    .pytest_cache/
    ```
    <br>

- <b>Setting up the pre-commit hook</b>

    Create the pre-commit hook file in `.git/hooks/`.
    ```bash
    touch .git/hooks/pre-commit
    nano .git/hooks/pre-commit
    ```

    The hook runs `flake8` first, then `pytest`. If either fails, the commit is aborted.
    ```bash
    #!/bin/bash

    echo "Running flake8..."
    flake8 orange.py
    if [ $? -ne 0 ]; then
        echo "flake8 failed. Fix linting errors before committing."
        exit 1
    fi

    echo "Running pytest..."
    pytest orange_test.py
    if [ $? -ne 0 ]; then
        echo "Tests failed. Fix them before committing."
        exit 1
    fi
    ```

    Make it executable.
    ```bash
    chmod +x .git/hooks/pre-commit
    ```
    <br>

- <b>Hook in action - catching issues before committing</b>

    Add everything and try to commit.
    ```bash
    git add .
    git commit -m "initial commit"
    ```

    The hook runs flake8 first and blocks the commit with linting errors -
    ```
    orange.py:4:1: E302 expected 2 blank lines, found 1
    orange.py:11:9: F841 local variable 'unused_variable' is assigned to but never used
    orange.py:11:70: W291 trailing whitespace
    orange.py:50:72: W291 trailing whitespace
    orange.py:52:67: W291 trailing whitespace
    ```

    Fix the linting issues in `orange.py` and try again. This time flake8 passes and pytest runs — but two tests fail because of the bugs in the code -
    ```
    FAILED orange_test.py::test_basic_rotting - assert 1 == 4
    FAILED orange_test.py::test_impossible_case - assert 1 == -1
    ```

    Fix the two bugs (`cnt + 1` → `cnt - 1` and `return 1` → `return -1`) and try committing again. Now All 3 tests pass and the commit goes through -
    ```
    orange_test.py ...

    3 passed in 0.01s
    [master (root-commit) fed6499] initial commit
     4 files changed, 73 insertions(+)
     create mode 100644 .flake8
     create mode 100644 .gitignore
     create mode 100644 orange.py
     create mode 100644 orange_test.py
    ```

- <b> how Git hooks can improve code quality in collaborative projects </b>

    - Hooks automate testing and enforce it at every stage of the Git workflow. You don't rely on people 
    - remembering to run tests manually. Because hooks run checks before changes are committed or pushed, bugs never make it into production.
