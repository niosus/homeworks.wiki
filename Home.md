```
Author: niosus
Branch: guessing-game
Commit: 6643841f332f5c47ad999e3cd9cabd25540dea1d
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ❌ |
| Homework 1 | Print hello world | Build succeeded | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build succeeded | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build succeeded | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ❌ |

# Encountered errors

<details><summary><b>Example homework | Copy of the example (fill me) | Ls output test</b></summary>

**`stderr`**
```apiblueprint
commands.sh: 1: ls: not found

```

**`stdout`**
```

```

--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess after some searching</b></summary>

**`stderr`**
```apiblueprint
Given input: ''
Your output 'Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
I've generated a number. Try to guess it!
Please provide the next guess: Your number is too small. Try again!
Please provide the next guess: Your number is too big. Try again!
Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!'
Expected output: 'Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
I've generated a number. Try to guess it!
Please provide the next guess: Your number is too big. Try again!
Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!'
```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
I've generated a number. Try to guess it!
Please provide the next guess: Your number is too small. Try again!
Please provide the next guess: Your number is too big. Try again!
Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```

--------

</details>

--------
With ❤️ from Homework Bot 🤖
