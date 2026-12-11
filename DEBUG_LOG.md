# Debugging Homework: Armen Sardaryan

## Bug Hunt

### 1. git status says “not a git repository”

* What happened: Expected repo status, got fatal: not a git repository.
* My guess: I moved out of the bughunt folder after cd ...
* How I checked: Ran pwd and saw I was in the parent directory.
* Fix: Ran cd bughunt; git status worked again.

### 2. cat tolmaa.txt says “No such file or directory”

* What happened: Expected the recipe, got No such file or directory.
* My guess: Typo in the filename (`tolmaa.txt`).
* How I checked: Ran ls and saw the file is named tolma.txt.
* Fix: Ran cat tolma.txt, which printed the recipe.

### 3. git commit fails to commit lavash.txt

* What happened: Ran git commit, got nothing added to commit.
* My guess: Forgot to stage lavash.txt first.
* How I checked: Ran git status and saw lavash.txt was untracked.
* Fix: Ran git add lavash.txt then git commit -m “Add lavash”.

### 4. git switch desert says “invalid reference”

* What happened: Tried switching to desert, got fatal: invalid reference: desert.
* My guess: The branch desert does not exist yet.
* How I checked: Ran git branch and saw only main.
* Fix: Ran git switch -c desert to create and switch to it.

### 5. Python Station A: NameError: name ‘totl’ is not defined

* What happened: Code crashed on line 3 with NameError: name ‘totl’ is not defined.
* My guess: Typo in variable name (`totl` instead of `total`).
* How I checked: Checked line 2 (`total = sum(grades)`).
* Fix: Changed totl to total on line 3; printed the average.

### 6. Python Station B: prints 500500500 instead of 1500

* What happened: Expected 1500, got 500500500.
* My guess: ”500” is a string on line 1, so * 3 repeats the text.
* How I checked: Checked line 1 and saw quotes around ”500”.
* Fix: Removed quotes (`price = 500`); printed Total: 1500.

### 7. Python Station C: FileNotFoundError for recipe.txt

* What happened: Line 1 crashed with FileNotFoundError: ‘recipe.txt’.
* My guess: Filename typo (singular instead of plural).
* How I checked: Checked the folder and saw recipes.txt.
* Fix: Changed ”recipe.txt” to ”recipes.txt” on line 1.

### 8. Python Station D: IndexError: list index out of range

* What happened: Expected ”Wed”, got IndexError on line 2.
* My guess: Lists are 0-indexed, so index 3 doesn’t exist.
* How I checked: Counted elements from 0 (0 = ”Mon”, 1 = ”Tue”, 2 = `”Wed”`).
* Fix: Changed days[3] to days[2]; printed ”Wed”.

### 9. Real Problem: git push rejected (Updates were rejected)

* What happened: Ran git push, got ! [rejected] main -> main (fetch first).
* My guess: My teammates pushed new commits to main that I don’t have locally.
* How I checked: Ran git status and saw my local branch was behind origin/main.
* Fix: Ran git pull to sync changes, then git push succeeded.

## Treasure Map Answers

| Question | Answer |
| :— | :— |
| What does the program do? | Reads ingredient amounts from a recipe, scales them for a given number of people, and saves the new recipe to a file. |
| Which file does it read? | tolma.txt |
| Which file does it create? | tolma_for_6.txt |
| The original recipe is for how many people? | 4 people. |
| What would you change to cook for 10 people? | Change PEOPLE = 6 to PEOPLE = 10 on line 2. |
| What happens if tolma.txt is missing? | Python crashes with a FileNotFoundError. |
