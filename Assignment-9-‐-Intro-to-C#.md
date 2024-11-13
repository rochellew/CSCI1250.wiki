## Overview
In this assignment, you will demonstrate your understanding and proficiency with arithmetic, variables, output, user input, arrays, decision structures and functions.

## Procedure
1. To complete this assignment, you will need the following:
    a.	Visual Studio 2022
2.	Submit your finalized project to D2L using the following procedure:
    - Visual Studio saves your project in a folder that has the name you entered when you created your project. Open that folder.
    - In that folder, you will see another folder, also named after your project. Open that folder.
    - In that folder, you will see two folders named “bin” and “obj”. Delete these folders.
    - Return to the very first folder. Zip that folder and submit that file to the dropbox.
# Part 1: Name Function 
1.	Create a function that asks the user to input their name.
2.	Return the user’s name as a `string`.
# Part 2: Number Input Function
1.	Create a function that asks a user for input, given a prompt. The prompt is a parameter for this function and should be a `string`.
2.	Display the prompt to the user, and then ask for input.
3.	Return the input as an `int`.
## Challenge
Once you’ve finished, try to ensure that the user really entered a number, to avoid a program crash. If they didn’t enter a number, ask them to try again. This is called **input validation**.
# Part 3: Pet Survey
1.	Create a function that asks a user about their pets.
2.	This function will determine the following:
a.	Does the user have any dogs?
b.	Does the user have any cats?
c.	Does the user have any other pets?
3.	Return this information as an array of Booleans (a `bool[]`).
## Challenge
Once you’ve finished, try to add other types of pets to the store. How does this affect this function and other functions?  
# Part 4: Pet Count Survey
1.	Create a function that asks the user how many of each type of pet they have, only if they have that kind of pet. This function should take an array of Booleans (a `bool[]`) as a parameter.
2.	This function will determine the following:
    - How many dogs does the user have? If they answered “no” in part 4, this prompt should be skipped and a 0 should be filled in instead.
    - How many dogs does the user have? If they answered “no” in part 4, this prompt should be skipped and a 0 should be filled in instead.
    - How many other pets does the user have? If they answered “no” in part 4, this prompt should be skipped and a 0 should be filled in instead.
3.	Return this information as an array of integers (an `int[]`).
# Part 5: Display Order Function
1.	Create a function to display the following set of information: 
   - The user’s name.
   - IF the user has dogs, the number of dogs.
   - IF the user has cats, the number of cats.
   - The total number of pets the user has.
   - The total pounds of food for the order, based on the following information:
       - Dogs will need 2 pounds of food, each.
       - Cats will need 1 pound of food, each.
       - Other pets will need 1.25 pounds of food, each.
   - The total cost of the order. (Each pound of food will cost the user $3.99)

💡HINT: This function will need to take multiple parameters.

# Part 6: Demonstration
Using the functions that you have created so far, demonstrate their usage in `Main`. Your final program should execute as follows:
1.	Greet a user as they enter the pet store.
2.	Ask the user what their name is.
3.	Ask the user what types of pets they have.
4.	Ask the user how many of each pet they have.
5.	Display their order based on their answers.
