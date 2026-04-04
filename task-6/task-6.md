# 6. Using Git Stash

- <b>Setup</b>

    Initialize a local git repo and create `pokemon.py`.
    ```bash
    git init
    touch pokemon.py
    nano pokemon.py
    ```

    `pokemon.py` looks like this -
    ```python
    class Pokemon:
        def __init__(self, name=None):
            self.name = name
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"


    pokemon_1 = Pokemon("Psyduck")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pickachu")
    print(pokemon_2.says())
    ```

    add and commit.
    ```bash
    git add pokemon.py
    git commit -m "initial commit"
    ```

    output:
    ```
    [master (root-commit) 33b31a1] initial commit
     1 file changed, 15 insertions(+)
     create mode 100644 pokemon.py
    ```
    <br>

- <b>Stashing changes</b>

    Make some changes to `pokemon.py` - add a Charmander instance at the bottom.
    ```bash
    nano pokemon.py
    ```

    `pokemon.py` now looks like this -
    ```python
    class Pokemon:
        def __init__(self, name=None):
            self.name = name
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"


    pokemon_1 = Pokemon("Psyduck")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pickachu")
    print(pokemon_2.says())

    # accessing instance variable
    pokemon_3 = Pokemon()
    pokemon_3.name = "Charmander"
    print(pokemon_3.says())
    ```

    These changes aren't ready to commit yet. Stash them so we can switch branches to work on something else.
    ```bash
    git add pokemon.py
    git stash push
    ```

    output:
    ```
    Saved working directory and index state WIP on master: 33b31a1 initial commit
    ```

    Note that after stashing, the working directory is identical to the last commit. The uncommited changes will be stashed. 

    We can check the stashes by:
    ```bash
    git stash list
    ```

    output:
    ```
    stash@{0}: WIP on master: 33b31a1 initial commit
    ```
    <br>

- <b>Working on the test branch</b>

    Create a `test` branch and switch to it.
    ```bash
    git branch test
    git switch test
    ```

    Add an `evolve` method to `pokemon.py` on this branch.
    ```bash
    nano pokemon.py
    ```

    `pokemon.py` on the `test` branch now looks like this -
    ```python
    class Pokemon:
        def __init__(self, name=None):
            self.name = name
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!"

        def evolve(self) -> str:
            if self.name == "Psyduck":
                self.evolved_name = "Golduck"
            
            elif self.name == "Pickachu":
                self.evolved_name = "Raichu"
            
            elif self.name == "Charmander":
                self.evolved_name = "Charmeleon"

            return f"{self.name} evolved into {self.evolved_name}!!!"

    psyduck = Pokemon("Psyduck")
    print(psyduck.says())

    pickachu = Pokemon("Pickachu")
    print(pickachu.says())

    print(pickachu.evolve())
    ```

    add and commit.
    ```bash
    git add pokemon.py
    git commit -m "add evolve method"
    ```

    output:
    ```
    [test e3b73d7] add evolve method
     1 file changed, 18 insertions(+), 5 deletions(-)
    ```
    <br>

- <b>Popping the stash and merging</b>

    Switch back to `master` and pop the stash to restore the changes we saved earlier.
    ```bash
    git switch master
    git stash pop
    ```

    output:
    ```
    On branch master
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
        modified:   pokemon.py

    Dropped refs/stash@{0} (3a17cab76eaae8e50c4dab2612e3e33326dfc732)
    ```

    The stashed changes will be written to the working tree (`charmander` instance). We can continue working on the `master` branch and commit whenever.

    ```bash
    git add pokemon.py
    git commit -m "create charmander instance"
    ```

    output:
    ```
    [master 8a1b832] create charmander instance
     1 file changed, 6 insertions(+)
    ```

    Optionally we can also merge the `test` branch into `master`.
    ```bash
    git merge -m "merging test branch" test
    ```

    output:
    ```
    Auto-merging pokemon.py
    CONFLICT (content): Merge conflict in pokemon.py
    Automatic merge failed; fix conflicts and then commit the result.
    ```

    Both branches modified `pokemon.py`, so there's a conflict. Resolve it manually.
    ```bash
    nano pokemon.py
    git add pokemon.py
    git commit
    ```

    output:
    ```
    [master 3c2fa87] merging test branch
    ```

    The final `pokemon.py` after resolving looks like this -
    ```python
    class Pokemon:
        def __init__(self, name=None):
            self.name = name
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!"

        def evolve(self) -> str:
            if self.name == "Psyduck":
                self.evolved_name = "Golduck"
            
            elif self.name == "Pickachu":
                self.evolved_name = "Raichu"
            
            elif self.name == "Charmander":
                self.evolved_name = "Charmeleon"

            return f"{self.name} evolved into {self.evolved_name}!!!"

    psyduck = Pokemon("Psyduck")
    print(psyduck.says())

    pickachu = Pokemon("Pickachu")
    print(pickachu.says())
    print(pickachu.evolve())

    # accessing instance variable
    charmander = Pokemon()
    charmander.name = "Charmander"
    print(charmander.says())
    ```

- <b> view and manage multiple stashes </b>
    Note: for convinience, delete all the files and `.git/` directory.

    Initialize a local git repo and create `pokemon.py`.
    ```bash
    git init
    nano pokemon.py
    ```

    `pokemon.py` looks like this -
    ```python
    class Pokemon:
        def __init__(self, name=None):
            self.name = name
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"


    pokemon_1 = Pokemon("Psyduck")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pickachu")
    print(pokemon_2.says())
    ```

    add and commit.
    ```bash
    git add pokemon.py
    git commit -m "add pokemon.py"
    ```

    output:
    ```
    [master (root-commit) 3159bbf] add pokemon.py
        1 file changed, 15 insertions(+)
        create mode 100644 pokemon.py
    ```
    <br>

    - <b>Stashing multiple changes</b>

        Add a Charmander instance to `pokemon.py`:
        ```
        pokemon_3 = Pokemon("Charmander")
        print(pokemon_3.says())
        ``` 
        and stash it.
        
        ```bash
        git stash
        ```

        output:
        ```
        Saved working directory and index state WIP on master: 3159bbf add pokemon.py
        ```

        Add Squirtle instance:
        ```
        pokemon_4 = Pokemon("Squirtle")
        print(pokemon_4.says())
        ```

        and stash it.

        ```bash
        git stash
        ```

        Now add a Snorlax instance:
        ```
        pokemon_5 = Pokemon("Snorlax")
        print(pokemon_5.says())
        ```

        and stash that too.

        ```bash
        git stash
        ```

        output:
        ```
        Saved working directory and index state WIP on master: 3159bbf add pokemon.py
        ```

        check the stash list:
        ```bash
        git stash list
        ```

        output:
        ```
        stash@{0}: WIP on master: 3159bbf add pokemon.py
        stash@{1}: WIP on master: 3159bbf add pokemon.py
        stash@{2}: WIP on master: 3159bbf add pokemon.py
        ```
        <br>

    - <b>Dropping and popping specific stashes</b>

        To drop the stash with Snorlax instance:
        ```bash
        git stash drop stash@{0}
        ```

        output:
        ```
        Dropped stash@{0} (50942560ba9491fa376ce1b9c49112e3dbe144b4)
        ```

        Now pop stash to restore the Charmander changes (use the `stash@{1}`). 
        ```bash
        git stash pop stash@{1}
        ```

        output:
        ```
        On branch master
        Changes not staged for commit:
          (use "git add <file>..." to update what will be committed)
          (use "git restore <file>..." to discard changes in working directory)
            modified:   pokemon.py

        Dropped stash@{1} (673d060982c356a14e5ede99b61c465b120529ce)
        ```

        `pokemon.py` now has the Charmander instance restored -
        ```python
        class Pokemon:
            def __init__(self, name=None):
                self.name = name
                if name:
                    print(f"You got {name}!")

            def says(self) -> str:
                return f"{self.name} says {self.name}!!!"


        pokemon_1 = Pokemon("Psyduck")
        print(pokemon_1.says())

        pokemon_2 = Pokemon("Pickachu")
        print(pokemon_2.says())

        pokemon_3 = Pokemon("Charmander")
        print(pokemon_3.says())
        ```

        add it to staging.
        ```bash
        git add pokemon.py
        ```
        <br>

    - <b>Stash conflict</b>

        Now, only one stash, i.e., with Squirtle instance remains. pop the stash using: 
        ```bash
        git stash pop
        ```

        output:
        ```
        Auto-merging pokemon.py
        CONFLICT (content): Merge conflict in pokemon.py
        On branch master
        Unmerged paths:
          (use "git restore --staged <file>..." to unstage)
          (use "git add <file>..." to mark resolution)
            both modified:   pokemon.py
        ```

        A conflict happens because both the staged changes and the stash touched the same area of the file. `pokemon.py` now has conflict markers -
        ```
        <<<<<<< Updated upstream
        pokemon_3 = Pokemon("Charmander")
        print(pokemon_3.says())

        =======
        pokemon_4 = Pokemon("Squirtle")
        print(pokemon_4.says())
        >>>>>>> Stashed changes
        ```

        Resolve it manually by keeping both.
        Now we can add `pokemon.py` and commit.

        ```bash
        git add pokemon.py
        git commit -m "add charmander and squirtle instances"
        ```

        output:
        ```
        [master aaa1003] add charmander and squirtle instances
         1 file changed, 6 insertions(+)
        ```
