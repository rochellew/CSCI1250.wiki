# 🔥 Temperature Converter Application ❄️ 

## Overview
You will be creating a temperature converter that allows the user to enter a temperature and a unit of measurement (Kelvin, Fahrenheit, or Celsius). The program will then provide the user with output that indicates that temperature across all units of measurement. 

ℹ️ For example, if the user enters ```32``` and ```F```, the program should output ```32F 0C 273.15K```, or something analogous. 

## Instructions
1. Create a new ```Python``` file called ```last_assignment_4.py```, replacing ```last``` with your last name. 
2. Implement user input for temperature.
    * You will want to make sure that you are _parsing_ the ```string``` input as a floating-point number.
3. Implement user input for unit of measurement
    * Accept from the user a string ("F", "C", or "K") which represents the unit of measurement.
4. Create a decision structure that will perform the appropriate action based on the input unit of measurement.
    * Use an ```if-else-if``` structure here to check for "F", "C", or "K". Anything other than these letters should be handled by your ```else``` clause.
    * Based on the entered unit of measurement, perform the calculation to obtain the temperature in the other units.
        * I.e., The user enters "C" for a unit of measurement; if the unit is equal to "C", obtain the temperature in Fahrenheit and Kelvin.
    * You may use the ```upper()``` or ```lower()``` function to handle capitalization-related bugs.
        * e.g., The user enters the string "k" and you store it in a variable called unit. The if statement ```if unit.upper() == "K":``` will capitalize ```unit```, then check its value.

See the following table for the formulas you will need to perform the temperature conversions:

<p align = "center">

Unit | Converted To | Formula
--- | --- | ---
Fahrenheit | Celsius | $C=(F-32)*5/9$
Fahrenheit | Kelvin | $K=(F-32)*5/9+273.15$
Kelvin | Fahrenheit | $F=(K-273.15)*9/5+32$
Celsius | Kelvin | $K=C+273.15$
Kelvin | Celsius | $C=K-273.15$

</p>

Below is an example of the output your program could generate in the terminal.

```plaintext
----------------------------------------
- Welcome to my Temperature Converter! -
----------------------------------------

Please enter a temperature: 32
Please enter a unit of measurement: F

Based on the provided temperature (32F), I have calculated the following...

Fahrenheit:    32
Celsius:       0
Kelvin:        273.15

----------------------------------------
Thank you for using my application!
```

## Submission 
Submit ```last_assignment_4``` to the DropBox on D2L by the specified due date.