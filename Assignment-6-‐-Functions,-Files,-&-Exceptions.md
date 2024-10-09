# Slider Puzzle Game Overview
In this assignment, you have been given starter code (`slider_puzzle.py` located [here](https://github.com/rochellew/CSCI1250/blob/main/slider_puzzle.py) in the code of this repository) that you will need to modify according to the instructions below. You will be adding in functionality to save and load game data for a user playing the game. 

ℹ️ You may need to install the `PyGame` module using `pip` -- you can do this in the terminal or command prompt with the command `pip install pygame`. 

# Part 1: Code Exploration
Familiarize yourself with the game and its code prior to modifying it. The arrow keys (up, down, left, and right) will move the tiles into the blank tile slot. The goal of this slider puzzle is to place the tiles in the order shown below.

<p align = "center">
<img src="https://github.com/user-attachments/assets/24af08cd-c0ec-458a-a8bb-fef49976eee2">
</p>

* Explore the code, and provide a brief writeup of what each of the functions do. 
    * Include things like the function parameters, what they return, and how they work.
* Do this to the best of your ability, but make sure to be thorough.
    * E.g., The `is_solved` function returns `flat_puzzle == correct`. What does this mean in the context of the slider puzzle game?

# Part 2: Code Modification

ℹ️ Remember that, unless otherwise specified, Python will look in the working directory/folder for files by default. So, if you do not provide an absolute file path, the application will assume that your save file is located in **the same folder** as your code.

## `PyGame` Initialization
* On line 15, change the `my_name` variable's value to your first and last name.

## Save Game Function
1. Create a function called `save_game_state` that accepts two arguments -- the puzzle and a file name, a string with the default value of `saved_game.txt`.
2. The `try` and `except` logic are below.

### Try
* Open the file referenced by the file name parameter in `write` mode.
* For every row in the puzzle provided to the function, write the puzzle line to the `.txt` file. 
    * This can be done with the following line of code (assuming you name your iteration variable `row`, and your file object reference variable `file`.

```python
file.write(' '.join(map(str, row)) + '\n')
```
* Close the file.
* Display a successful save message with a `print` statement.

### Except
* Catch the exception and display its message with the following code.

```python
except IOError as e:
    print(f"An error occured while saving the game: {e}")
```

## Load Game Function
1. Create a function called `load_game_state` that accepts a single argument -- the file name, a string with the default value of `saved_game.txt`.
2. The `try` and `except` logic are below.

### Try
* Open the file referenced by the file name parameter in `read` mode.
* Create an empty list that will represent the puzzle state (e.g., `puzzle = []`)
* For every line in the file:
    * Create a row variable that will contain the values from the file.
    * Append the newly-created row to the puzzle list.
        * These can be achieved with the following lines of code, assuming you named your iteration variable `row` and your puzzle list variable `puzzle`.

```python
row = list(map(int, line.split()))
puzzle.append(row)
```
* Display a successful load message with a `print` statement.
* Return the puzzle list (`return puzzle` assuming you named your puzzle list `puzzle`)

### Except
ℹ️ There are two types of exceptions we want to catch here -- `FileNotFoundError` and `IOError`. As such, you will have two `except` clauses.
* `except FileNotFoundError:`
    * Display a message that the save file could not be found with a `print` statement.
    * Return `None`.
* `except IOError as e:`
    * Display an error message related to the file, using `e` as you did in the `save_game_state` `except` clause.
    * Return `None`.

## Adding the Functions to `main()`.
Now that the functions have been created, we will add their capabilities to the `main` function, allowing the user to save and load their game data.

1. Search through `main()` for the `TODO` comment (should be line 73 prior to adding the functions).
2. Add an `if` statement that checks whether the `event.key` pressed was `pygame.K_s`, or the "S" key. If so, call the `save_game_state` function, passing in `puzzle` as an argument.
3. Add an `elif` statement that checks whether the `event.key` pressed was `pygame.K_l`, or the "L" key. If so, create a variable to store the loaded puzzle, and set its value to the result of the `load_game_state` function.
   * Create a nested `if` statement within the `elif` statement to check if the loaded puzzle variable is NOT `None`. If so, set `puzzle`'s value to the loaded puzzle variable's value.

## Play the Game! (You have to win 😝)
Play the slider puzzle game, and achieve a win. Once you do so, take a screenshot of the `PyGame` application. **Make sure you include the title bar of the window**.

# Submission
Submit the following items to D2L by the specified due date.
* Your writeup about the functionality of the `slider_puzzle.py` code.
* `slider_puzzle.py` Python program
* Screenshot of your victory screen (again **make sure** you capture the entire application when you take the screenshot, **including the title bar**).
