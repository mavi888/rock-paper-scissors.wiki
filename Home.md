**Tutorial level: Beginners**

_Explain programming - programming languages - programming environment_
_Javascript_
https://youtu.be/i2KHYUhtOlM?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG

In the next tutorial we are going to build a game using Javascript, this tutorial is intended for programming beginners and we will go through over important concepts in programming algorithms.

**Rules**
Rock paper scissors is a classic 2 player game. Each player chooses either rock, paper or scissors. The possible outcomes:

- Rock destroys scissors.
- Scissors cut paper.
- Paper covers rock.

Our code will break the game into 3 phases:
a. User makes a choice
b. Computer makes a choice
c. A compare function will determine who wins

## 1. User Choice - Variables
_About variables_
https://youtu.be/G41G_PEWFjE?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG
https://youtu.be/ijjVDBPwA1o?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG

We start by first asking the user which option they want to pick. We will later use this choice in the compare function to determine the winner.

_Instructions_

- To start this game we will open a new empty text file in our text editor of preference.
- Declare a variable called userChoice.
- Make the variable equal to the answer we get by asking the user "Do you choose rock, paper or scissors?

_Solution_
var userChoice = prompt("Do you choose rock, paper or scissors?");

## 2. Computer Choice: Part 1
Awesome! We now need the computer to make a choice. The game is only going to be fun if the computer chooses randomly. Luckily JavaScript has something that can help with this.

If we declare a variable and make it equal to Math.random(), that variable will equal a number between 0 and 1.

_Instructions_
- Under your previous code, declare a variable called computerChoice and make it equal to Math.random().
- Print out computerChoice so you can see how Math.random() works. This step isn't needed for the game - just useful for learning!

_Solution_
userChoice = prompt("Do you choose rock, paper or scissors?");
var computerChoice = Math.random();
console.log(computerChoice);

## 3. Computer Choice: Part 2 - Conditionals

_About conditionals_
bill gates https://youtu.be/fVUL-vzrIcM?list=PLzdnOPI1iJNdTons2KpvG_j1S90jploN8
https://youtu.be/y3rCKJNOwpA?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG
https://youtu.be/UDi7xgIIW8E?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG
https://youtu.be/kyFdniI-ZZs?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG

We have computerChoice but it now equals a random number between 0 and 1. We need to somehow translate this random number into a random choice of rock, paper, or scissors. How do we do this?!

If computerChoice is between 0 and 0.33, make computerChoice equal to "rock".
If computerChoice is between 0.34 and 0.66, make computerChoice equal to "paper".
If computerChoice is between 0.67 and 1, make computerChoice equal to "scissors".

But there are three outcomes! Using if / else only lets us have two outcomes. What now?! We need to use if / else if / else. See the hint for the full syntax. You will laugh at how easy it is.

_Instructions_
- Under your existing code, write out the if / else if / else statement.
- In the respective code blocks, change the value of computerChoice based on the rules stated above. Remember, you do NOT have to use var when changing the value of a variable that already exists.

_Solution_
var userChoice = prompt("Do you choose rock, paper or scissors?");
var computerChoice = Math.random();
if (computerChoice < 0.34) {
    computerChoice = "rock";
} else if(computerChoice <= 0.67) {
    computerChoice = "paper";
} else {
    computerChoice = "scissors";
} console.log("Computer: " + computerChoice);

## 4. Both choices are the same! - Functions

_About functions_
chris bors - https://youtu.be/8T5acEwfJbw?list=PLzdnOPI1iJNdTons2KpvG_j1S90jploN8
https://youtu.be/yPWQfa4CHbw?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG
https://youtu.be/k7Ji1E97-V0?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG

Now comes the fun part! We need to create a function. It will take two parameters (ie. the two choices made) and then return the winning choice.

When programming a game like this, you have to first figure out all the various outcomes. One outcome is that the choice the user makes is equal to the choice the computer makes.

_Instructions_
- We carried over the code from the previous section, but it is a comment. Leave it there for now.
- Below the comment, declare a function called compare.
- It takes two parameters, choice1 and choice2.
- Inside the function, write an if statement. If choice1 === choice2, then return "The result is a tie!"

_Solution_
function compare (choice1, choice2) {
    if (choice1 === choice2) {
        return "The result is a tie!";
    }
}

## 5. What if choice1 is rock?
You're doing great! Now we consider the other scenarios. Let's break the problem down a little. What if choice1 is "rock"? Given choice1 is "rock",

a. if choice2 === "scissors", then "rock" wins.
b. if choice2 === "paper", then "paper" wins.

How do we structure this? It's a bit different from what we have already seen. We will first have an if statement. And then the code inside that if statement will be... another if statement!

## 6. What if choice1 is paper?
Now what if choice1 is "paper"? Given choice1 is "paper",

a. if choice2 === "rock", then "paper" wins.
b. if choice2 === "scissors", then "scissors" wins.

_Instructions_
- Inside the compare() function under the existing code, write another else if statement where the condition is choice1 === "paper".
- Inside this else if statement, write an if / else statement. If choice2 === "rock", return "paper wins". Else, return "scissors wins".

## 7. What if choice1 is scissors?
Lastly, what if choice1 is "scissors"? Given choice1 is "scissors",

a. if choice2 === "rock", then "rock" wins.
b. if choice2 === "paper", then "scissors" wins.

_Instructions_
- Under your old code, use the same structure as the past two exercises and finish off your function.
- We need to use the variables userChoice and computerChoice. Uncomment the first lines of the code by deleting /* on line 1 and */ on line 9, the variables are now active and can be called.
- Call your function and pass in userChoice and computerChoice as your two arguments.

_Solution_
var userChoice = prompt("Do you choose rock, paper or scissors?");
var computerChoice = Math.random();
if (computerChoice < 0.34) {
    computerChoice = "rock";
} else if(computerChoice <= 0.67) {
    computerChoice = "paper";
} else {
    computerChoice = "scissors";
} console.log("Computer: " + computerChoice);
compare(userChoice, computerChoice);

function compare (choice1, choice2) {
    if (choice1 === choice2) {
        return "The result is a tie!";
    } else if (choice1 === "rock") {
        if (choice2 === "scissors") {
            return "rock wins";
        } else {
            return "paper wins";
        }
    } else if (choice1 === "paper") {
        if (choice2 === "scissors") {
            return "scissors wins";
        } else {
            return "paper wins";
        }
    } else if (choice1 === "scissors") {
        if (choice2 === "paper") {
            return "scissors wins";
        } else {
            return "rock wins";
        }
    }
}

## 8. Get the winner out of 3 rounds - Loops

_About loops_
zuckerberg https://youtu.be/hYvcoRkAkOU?list=PLzdnOPI1iJNdTons2KpvG_j1S90jploN8
https://youtu.be/G8hfAk4PfOM?list=PLzdnOPI1iJNcNth0Qzi5msqd-ZLEqIlrG