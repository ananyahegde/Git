# 7. Cherry-Picking Commits Between Branches 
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
    [master (root-commit) dfb131d] initial commit
     1 file changed, 15 insertions(+)
     create mode 100644 pokemon.py
    ```

    Create two branches from this commit.
    ```bash
    git branch feature
    git branch bugfix
    ```
    <br>

- <b>Work on the feature branch</b>

    Switch to `feature` and add an `evolve` method.
    ```bash
    git switch feature
    nano pokemon.py
    ```

    `pokemon.py` now -
    ```python
    class Pokemon:
        def __init__(self, name=None):
            self.name = name
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"

        def evolve(self) -> str:
            if self.name == "Psyduck":
                self.evolved_name = "Golduck"
            
            elif self.name == "Pickachu":
                self.evolved_name = "Raichu"
            
            elif self.name == "Charmander":
                self.evolved_name = "Charmeleon"

            return f"{self.name} evolved into {self.evolved_name}!!!"

    pokemon_1 = Pokemon("Psyduck")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pickachu")
    print(pokemon_2.says())
    ```

    ```bash
    git add pokemon.py
    git commit -m "implement evolve method"
    ```

    output:
    ```
    [feature 847cde4] implement evolve method
     1 file changed, 11 insertions(+)
    ```

    Now add a `type` parameter to `__init__` and fix the Pikachu typo.
    ```bash
    nano pokemon.py
    ```

    `pokemon.py` now -
    ```python
    class Pokemon:
        def __init__(self, name=None, type=None):
            self.name = name
            self.type = type
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"

        def evolve(self) -> str:
            if self.name == "Psyduck":
                self.evolved_name = "Golduck"
            elif self.name == "Pickachu":
                self.evolved_name = "Raichu"
            elif self.name == "Charmander":
                self.evolved_name = "Charmeleon"
            return f"{self.name} evolved into {self.evolved_name}!!!"


    pokemon_1 = Pokemon("Psyduck", "Water/Psychic")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pikachu", "Electric")
    print(pokemon_2.says())
    ```

    ```bash
    git add pokemon.py
    git commit -m "add type variable"
    ```

    output:
    ```
    [feature f77ef12] add type variable
     1 file changed, 5 insertions(+), 6 deletions(-)
    ```

    Add a `trainer` method.
    ```bash
    nano pokemon.py
    ```

    `pokemon.py` now -
    ```python
    class Pokemon:
        def __init__(self, name=None, type=None):
            self.name = name
            self.type = type
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"

        def trainer(self, trainer_name):
            self.trainer = trainer_name
            print(f"{self.name} was caught by {trainer_name}!")

        def evolve(self) -> str:
            if self.name == "Psyduck":
                self.evolved_name = "Golduck"
            elif self.name == "Pickachu":
                self.evolved_name = "Raichu"
            elif self.name == "Charmander":
                self.evolved_name = "Charmeleon"
            return f"{self.name} evolved into {self.evolved_name}!!!"


    pokemon_1 = Pokemon("Psyduck", "Water/Psychic")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pikachu", "Electric")
    print(pokemon_2.says())
    print(pokemon_2.evolve())
    print(pokemon_2.trainer("Ash"))
    ```

    ```bash
    git add pokemon.py
    git commit -m "implement trainer method"
    ```

    output:
    ```
    [feature d0820cc] implement trainer method
     1 file changed, 6 insertions(+)
    ```
    <br>

- <b>Work on the bugfix branch</b>

    Switch to `bugfix`. This branch is still at the initial commit, so `pokemon.py` is the original file. Fix the print message and the Pikachu typo.
    ```bash
    git switch bugfix
    nano pokemon.py
    ```

    `pokemon.py` now -
    ```python
    class Pokemon:
        def __init__(self, name=None):
            self.name = name
            if name:
                print(f"You got a {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"


    pokemon_1 = Pokemon("Psyduck")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pikachu")
    print(pokemon_2.says())
    ```

    ```bash
    git add pokemon.py
    git commit -m "minor fix"
    ```

    output:
    ```
    [bugfix 12e5d7f] minor fix
     1 file changed, 2 insertions(+), 2 deletions(-)
    ```
    <br>

- <b>Cherry-picking specific commits onto master</b>

    Switch to `master`. Instead of merging the entire `feature` branch, we only want to cherry-pick the "add type variable" commit (`f77e`) from it.
    ```bash
    git switch master
    git cherry-pick f77e
    ```

    This causes a conflict because `master` doesn't have the `evolve` method yet, but the commit being cherry-picked was made on top of it. Resolve it manually - keep the `type` changes and drop the evolve block.
    ```bash
    nano pokemon.py
    git add pokemon.py
    git cherry-pick --continue
    ```

    output:
    ```
    [master 0b0f45a] add type variable
     1 file changed, 4 insertions(+), 4 deletions(-)
    ```

    `pokemon.py` on master now -
    ```python
    class Pokemon:
        def __init__(self, name=None, type=None):
            self.name = name
            self.type = type
            if name:
                print(f"You got {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"

    pokemon_1 = Pokemon("Psyduck", "Water/Psychic")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pikachu", "Electric")
    print(pokemon_2.says())
    ```

    Now cherry-pick the bugfix commit (`12e5`) from the `bugfix` branch.
    ```bash
    git cherry-pick 12e5
    ```

    Another conflict - both commits touched `__init__`. Resolve it by keeping both the `type` parameter and the fixed print message.
    ```bash
    nano pokemon.py
    git add pokemon.py
    git cherry-pick --continue
    ```

    output:
    ```
    [master f059747] minor fix
     1 file changed, 1 insertion(+), 1 deletion(-)
    ```

    Final `pokemon.py` -
    ```python
    class Pokemon:
        def __init__(self, name=None, type=None):
            self.name = name
            self.type = type
            if name:
                print(f"You got a {name}!")

        def says(self) -> str:
            return f"{self.name} says {self.name}!!!"

    pokemon_1 = Pokemon("Psyduck", "Water/Psychic")
    print(pokemon_1.says())

    pokemon_2 = Pokemon("Pikachu", "Electric")
    print(pokemon_2.says())
    ```

    Final `git log` on master -
    ```
    commit f059747b27ca2f304e08721d5d1b833d1c00ab7a (HEAD -> master)
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 18:48:22 2026 +0530

        minor fix

    commit 0b0f45a5eca2c9a90a11730222506cca7116e058
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 18:43:01 2026 +0530

        add type variable

    commit dfb131d4c92b1230b74b18d2be57cb62f22f3c40
    Author: ananyahegde <ananyahegde533@gmail.com>
    Date:   Sat Apr 4 18:35:18 2026 +0530

        initial commit
    ```

    Only the two cherry-picked commits landed on `master` — not the entire `feature` or `bugfix` branch.
