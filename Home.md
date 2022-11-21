```
Author: niosus
Branch: no-strings-attached
Commit: a08e89845ce1cb629d197f9a76aa5c59caafd14c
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
|  |  | Guess after some searching | ✅ |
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


<details><summary><b>Homework 4 | Strings processing library | Build succeeded</b></summary>


**`Status code`** 1

**`stderr`**
```css
fatal: not a git repository (or any of the parent directories): .git
fatal: not a git repository (or any of the parent directories): .git
CMake Warning at cmake/UpdateSubmodules.cmake:17 (message):
  Cannot update submodules.  Git command failed with 128.
Call Stack (most recent call first):
  CMakeLists.txt:11 (include)


CMake Error at src/no_strings_attached/tests/CMakeLists.txt:1 (add_subdirectory):
  The source directory

    /tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/src/external/googletest

  does not contain a CMakeLists.txt file.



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
