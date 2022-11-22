```
Author: niosus
Branch: no-strings-attached
Commit: a58e6b38965d1967df80b6114148c99438c98b89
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
|  |  | Guess 1 out of 1 numbers | ❌ |
|  |  | Guess after some searching | ❌ |

# Encountered errors

<details><summary><b>Example homework | Copy of the example (fill me) | Ls output test</b></summary>


**`Status code`** 127

**`stderr`**
```css
commands.sh: 1: ls: not found

```


--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,6 +1,6 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number:
-Please provide the largest number:
+Please provide the smallest number: 
+Please provide the largest number: 
 I've generated a number. Try to guess it!
 Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number:
Please provide the largest number:
I've generated a number. Try to guess it!
Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```


--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess after some searching</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,7 +1,7 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number:
-Please provide the largest number:
+Please provide the smallest number: 
+Please provide the largest number: 
 I've generated a number. Try to guess it!
 Please provide the next guess: Your number is too small. Try again!
 Please provide the next guess: Your number is too big. Try again!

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
