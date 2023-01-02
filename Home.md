```
Author: niosus
Branch: no-strings-attached
Commit: c7e12b4249c3e770e2be6976191f3d9e0430bfd8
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
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |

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


<details><summary><b>Homework 4 | Strings processing library | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Unable to find executable: validation_tests_NOT_BUILT
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build
Test project /tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build
    Start 1: SplitTest.SplitDelimeterNotFound
1/8 Test #1: SplitTest.SplitDelimeterNotFound ...   Passed    0.00 sec
    Start 2: SplitTest.SplitTwoWordsOnString
2/8 Test #2: SplitTest.SplitTwoWordsOnString ....   Passed    0.00 sec
    Start 3: SplitTest.SplitMoreWords
3/8 Test #3: SplitTest.SplitMoreWords ...........   Passed    0.00 sec
    Start 4: SplitTest.RepeatedString
4/8 Test #4: SplitTest.RepeatedString ...........   Passed    0.00 sec
    Start 5: TrimValidationTest.TrimEmpty
5/8 Test #5: TrimValidationTest.TrimEmpty .......   Passed    0.00 sec
    Start 6: TrimValidationTest.TrimTrivial
6/8 Test #6: TrimValidationTest.TrimTrivial .....   Passed    0.00 sec
    Start 7: TrimValidationTest.TrimCorrect
7/8 Test #7: TrimValidationTest.TrimCorrect .....   Passed    0.00 sec
    Start 8: validation_tests_NOT_BUILT
Could not find executable validation_tests_NOT_BUILT
Looked in the following places:
validation_tests_NOT_BUILT
validation_tests_NOT_BUILT
Release/validation_tests_NOT_BUILT
Release/validation_tests_NOT_BUILT
Debug/validation_tests_NOT_BUILT
Debug/validation_tests_NOT_BUILT
MinSizeRel/validation_tests_NOT_BUILT
MinSizeRel/validation_tests_NOT_BUILT
RelWithDebInfo/validation_tests_NOT_BUILT
RelWithDebInfo/validation_tests_NOT_BUILT
Deployment/validation_tests_NOT_BUILT
Deployment/validation_tests_NOT_BUILT
Development/validation_tests_NOT_BUILT
Development/validation_tests_NOT_BUILT
8/8 Test #8: validation_tests_NOT_BUILT .........***Not Run   0.00 sec

88% tests passed, 1 tests failed out of 8

Total Test time (real) =   0.02 sec

The following tests FAILED:
	  8 - validation_tests_NOT_BUILT (Not Run)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
