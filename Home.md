```
Author: niosus
Branch: no-strings-attached
Commit: d58529ec71f497e7c6bfe666392d83b8958a1282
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
| Homework 4 | Strings processing library | Build succeeded | ❌ |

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


<details><summary><b>Homework 4 | Strings processing library | Build succeeded</b></summary>


**`Status code`** 1

**`stderr`**
```css
fatal: not a git repository (or any of the parent directories): .git
fatal: not a git repository (or any of the parent directories): .git
CMake Error at cmake/UpdateSubmodules.cmake:18 (message):
  /usr/bin/git;submodule;update;--init;--recursive failed with 128
Call Stack (most recent call first):
  CMakeLists.txt:11 (include)



```

**`stdout`**
```
-- The CXX compiler identification is GNU 9.4.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- CMAKE_BUILD_TYPE: Release
-- Updating git submodules:

-- Configuring incomplete, errors occurred!
See also "/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build/CMakeFiles/CMakeOutput.log".

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
