# Greetings
Welcome to CSCI 1250! This wiki format will be the format for many of your assignments in this course. Follow the instructions carefully, and make sure to review the Submission section at the end. Good luck :) 

## Assignment: Creating an NPC Behavior Script

### Overview
In your first assignment, you'll be designing a simple behavior script for a Non-Player Character (NPC) in a video game. They're an evil little imp named Tabasco.

<p align = "center">
<img src="https://github.com/user-attachments/assets/ddfc036d-8942-46d8-83e1-9fbba37a78c8" width = 100 alt="NPC art by William H. Rochelle">
</p>

$${\color{red}Tobasco}$$

Tabasco will have to make decisions based on the player's actions and the environment, such as following the player, attacking, or fleeing when health is low.

### Objectives
- Develop an understanding of basic algorithmic thinking.
- Write pseudocode to simulate Tobasco's behavior in a game.
- Apply conditional statements, loops, and simple variables to model decision-making.

### Instructions

#### 1. **Scenario Setup**:
- Tabasco is a mischievous imp in a medieval fantasy game, and can perform the following actions:
    - **Follow the player** if the player is nearby.
    - **Attack the player** if the player is within attack range.
    - **Flee** if Tobasco’s health is below a certain threshold.
    - **Idle** if the player is not nearby or Tobasco is not in danger.

#### 2. **Behavior Script Requirements**:
- Tabasco should check their environment to determine what action to take.
- Use pseudocode to outline the logic of the Tobasco’s decision-making process.
- Include conditional statements to handle different scenarios.

#### 3. **Pseudocode Example**:
- Here’s a basic structure to get you started:
   
```plaintext
# Here is an example of a comment!
// Here is another example of a comment!

Initialize Tobasco's health to 100
Initialize Tobasco's state to "Idle"

While game is running:
    If player is within follow range:
        Set Tobasco's state to "Follow Player"
    Else If player is within attack range:
        If Tobasco's health is above 30:
            Set Tobasco's state to "Attack Player"
        Else:
            Set Tobasco's state to "Flee"
    Else:
        Set Tobasco's state to "Idle"
       
    Perform action based on Tobasco's state:
        If state is "Follow Player":
            Move Tobasco towards player
        Else If state is "Attack Player":
            Reduce player health
        Else If state is "Flee":
            Move Tobasco away from player
        Else If state is "Idle":
            Tobasco does nothing
```

#### 4. **Your Tasks**:
- Create your own pseudocode script for Tobasco's behavior. Feel free to use the previous example as a starting point, but add more complexity, such as checking Tobasco's inventory for weapons, detecting multiple players, or interacting with objects in the environment.
- Make sure to comment your pseudocode to explain what each section does.

ℹ️ You can signify that a line of pseudocode is a comment by appending it with a ```#``` symbol or a ```//``` symbol.

- Choose one of your sections and create a flowchart that corresponds to the pseudocode. An example follows.

```plaintext
Perform action based on Tobasco's state:
    If state is "Follow Player":
        Move Tobasco towards player
    Else If state is "Attack Player":
        Reduce player health
    Else If state is "Flee":
        Move Tobasco away from player
    Else If state is "Idle":
            Tobasco does nothing
```
ℹ️ The above pseudocode can be mapped to the following flowchart.

<p align="center">
<img src="https://github.com/user-attachments/assets/ed56056c-cc76-4f24-8d5e-a70da1d0b895">
</p>

#### 5. **Submission**:
- Add your pseudocode to a text file called ```last_first_assignment1.txt```, replacing ```last``` and ```first``` with your last and first name, respectively.
- Submit your ```.txt``` file to the D2L drop box by the specified due date.
- Be creative and think about how the Tobasco should react in various game situations!

# Conclusion
Thank you for attempting this first assignment! Tabasco has to go back to bask in the conflagrant and iniquitous vibes of the Inferno, but he'll be back! 😈 
