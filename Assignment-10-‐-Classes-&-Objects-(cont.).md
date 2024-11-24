# Introduction
This assignment will test your abilities related to classes & objects in C#, along with the new topics of `static`, backing fields, properties, memory allocation, and UML.
## The `Student` Class

Use the following UML Class Diagram to create the `Student` class in C#.
<p align="center"><img style="width:40px" src="https://github.com/user-attachments/assets/d469d8e5-2bd9-47d2-bdfc-27672ce2e75b"></p>


### Fields & Properties
* Create a `private` backing field for each of the non-static private members.
* Create a `private` `static` field for `_idCounter` with a default value of `1000`. 
* Create a `public` property with `get` and `set` that corresponds to each of the backing fields.
    * The `get` accessor should return the value of the corresponding backing field.
    * The `set` accessor should set the value of the corresponding backing field.
        * Use the `value` keyword for this (e.g., `_id = value;`)
        * Ensure that the `set` attribute for `Id` only allows positive non-zero integers.
        * Ensure that the `set` attribute for `Name` only allows non-empty `string` data.
### Constructors
* The parameterized constructor in the UML should:
    * Set the value of `Id` to the result of the `GetNextId` method.
    * Set the value of `Name` to the value of the `name` parameter.
    * Set the value of `_courseCount` to 0
    * Set the reference value of `_grades` to reference a new array of doubles with a default size of 5.
### Methods
* `AddGrade` should:
    * Check whether the `grade` parameter value is between 0 and 100, and throw a new `ArgumentException` if not, displaying an appropriate error message.
    * Check whether the length of the `_grades` array is equal to `_courseCount`.
        * If yes, the array needs to be resized:
            * Create a new array that is twice the size of the `_grades` array, copy the contents of `_grades` into the new one, and then point the `_grades` reference to the newly-created array.
    * Add the `grade` parameter value to the `_grades` array at the index `_courseCount`.
    * Increment the `_courseCount` value by 1 (e.g., `_courseCount++`).
* `GetAverage` should:
    * Check whether the `_courseCount` is zero.
        * If yes, return 0.0.
    * Calculate the average of every grade item in `_grades` and return it.
* `GetNextId` should:
    * Increment the `idCounter` field by 1 and return the value (e.g., `return _idCounter++;`).
### The `ToString` method.
While not in the UML, it is best practice to include a `ToString` method in classes you plan on instantiating (like the `Student` class). The blank outline of a `ToString` method is provided below. Copy this into your `Student` class and make the following adjustments.
* Return a formatted string that lists the student's ID, name, and average grade (can call `GetAverage` from within the `ToString` method). 

```csharp
public override string ToString()
{
    // TODO: Instead of returning "", return a string as described in the instructions.
    return "";
}
```

## The Driver Class (`program.cs`)
In your driver class (`program.cs` by default), write a program that does the following:
* Prompt the user for a name.
* Create a new `Student` object, passing in the name obtained from the user.
* Allow the user to enter 10 grades for that student. 
    * Assuming you wrote `AddGrades` correctly, this should not cause conflicts with the default size of the `_grades` array. 
* Display the student object using the `ToString` method (e.g., `Console.WriteLine(myStudent.ToString());`) to display the appropriate information.

## Submission
* Delete the `.bin` and `.obj` folders from your project folder and create a zip file of the project.
    * `.zip` or `.7z` are both fine.
* MAKE SURE that your `.csproj`, `.sln`, and `.cs` files are all present.

⚠️ **I would highly recommend that you zip your work and, prior to submitting it, unzip it and make sure that it all runs okay.** ⚠️  

* Submit your zip file along with a `.png` screenshot of your program's output to the DropBox on D2L by the specified due date.
