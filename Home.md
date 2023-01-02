```
Author: niosus
Branch: no-strings-attached
Commit: fe5a80b4d365f08ce4821fd4d610822bfb2d84a5
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ❌ |
| Homework 1 | Print hello world | Build binary | ❌ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ❌ |

# Encountered errors

<details><summary><b>Example homework | Copy of the example (fill me) | Ls output test</b></summary>


**`Status code`** 127

**`stderr`**
```css
commands.sh: line 1: $'ls\r': command not found

```


--------

</details>


<details><summary><b>Homework 1 | Print hello world | Build binary</b></summary>


**`Status code`** 13

**`Input`**
```
c++ -std=c++17 hello.cpp -o hello
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1 +1 @@

-
+Hello World!

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing library | Configure CMake</b></summary>


**`Status code`** 1

**`stderr`**
```css
fatal: not a git repository (or any of the parent directories): .git
fatal: not a git repository (or any of the parent directories): .git
CMake Warning at cmake/UpdateSubmodules.cmake:18 (message):
  Cannot update submodules.  Git command failed with 128
Call Stack (most recent call first):
  CMakeLists.txt:11 (include)


CMake Error at CMakeLists.txt:24 (add_subdirectory):
  add_subdirectory given source "validation_tests" which is not an existing
  directory.



```

**`stdout`**
```
-- The CXX compiler identification is GNU 11.3.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- CMAKE_BUILD_TYPE: Release
-- Updating git submodules:

-- The C compiler identification is GNU 11.3.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Found Python: /opt/hostedtoolcache/Python/3.8.15/x64/bin/python3.8 (found version "3.8.15") found components: Interpreter 
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE  
-- Configuring incomplete, errors occurred!
See also "/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build/CMakeFiles/CMakeOutput.log".

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
