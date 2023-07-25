```
Author: niosus
Branch: homework5
Commit: 611b75db24b005e6557b8d6ab0743dc28baf4d91
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ❌ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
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
|  |  | Run your and validation tests | ✅ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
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


<details><summary><b>Homework 5 | Pixelator build | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/build
Test project /tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/build
      Start  6: StbImageTest.Initialization
      Start  8: StbImageTest.MoveAssignmentOperator
 1/16 Test  #6: StbImageTest.Initialization ........................   Passed    0.01 sec
      Start  7: StbImageTest.MoveConstructor
 2/16 Test  #8: StbImageTest.MoveAssignmentOperator ................   Passed    0.02 sec
      Start  3: PixelatedImageTest.DefaultConstructor
 3/16 Test  #3: PixelatedImageTest.DefaultConstructor ..............   Passed    0.00 sec
      Start  2: DrawerTest.SetFromImage
 4/16 Test  #2: DrawerTest.SetFromImage ............................   Passed    0.00 sec
      Start  4: PixelatedImageTest.ConstructorWithSize
 5/16 Test  #4: PixelatedImageTest.ConstructorWithSize .............   Passed    0.00 sec
      Start  5: PixelatedImageTest.AtMethod
 6/16 Test  #5: PixelatedImageTest.AtMethod ........................   Passed    0.00 sec
      Start  1: DrawerTest.Initialization
 7/16 Test  #7: StbImageTest.MoveConstructor .......................   Passed    0.02 sec
      Start  9: DrawerValidationTest.Initialization
 8/16 Test  #1: DrawerTest.Initialization ..........................   Passed    0.00 sec
      Start 10: DrawerValidationTest.SetFromImage
 9/16 Test  #9: DrawerValidationTest.Initialization ................   Passed    0.00 sec
      Start 11: PixelatedImageValidationTest.DefaultConstructor
10/16 Test #10: DrawerValidationTest.SetFromImage ..................   Passed    0.00 sec
      Start 12: PixelatedImageValidationTest.ConstructorWithSize
11/16 Test #11: PixelatedImageValidationTest.DefaultConstructor ....   Passed    0.00 sec
      Start 13: PixelatedImageValidationTest.AtMethod
12/16 Test #12: PixelatedImageValidationTest.ConstructorWithSize ...   Passed    0.00 sec
      Start 14: StbImageValidationTest.Initialization
13/16 Test #14: StbImageValidationTest.Initialization ..............***Failed    0.00 sec
Running main() from /tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageValidationTest.Initialization
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageValidationTest
[ RUN      ] StbImageValidationTest.Initialization
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/stb_image_test.cpp:13: Failure
Value of: image.empty()
  Actual: true
Expected: false

[  FAILED  ] StbImageValidationTest.Initialization (0 ms)
[----------] 1 test from StbImageValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageValidationTest.Initialization

 1 FAILED TEST

      Start 15: StbImageValidationTest.MoveConstructor
14/16 Test #13: PixelatedImageValidationTest.AtMethod ..............   Passed    0.00 sec
      Start 16: StbImageValidationTest.MoveAssignmentOperator
15/16 Test #15: StbImageValidationTest.MoveConstructor .............***Failed    0.00 sec
Running main() from /tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageValidationTest.MoveConstructor
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageValidationTest
[ RUN      ] StbImageValidationTest.MoveConstructor
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/stb_image_test.cpp:22: Failure
Value of: image.empty()
  Actual: true
Expected: false

[  FAILED  ] StbImageValidationTest.MoveConstructor (0 ms)
[----------] 1 test from StbImageValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageValidationTest.MoveConstructor

 1 FAILED TEST

16/16 Test #16: StbImageValidationTest.MoveAssignmentOperator ......***Failed    0.00 sec
Running main() from /tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageValidationTest.MoveAssignmentOperator
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageValidationTest
[ RUN      ] StbImageValidationTest.MoveAssignmentOperator
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/stb_image_test.cpp:36: Failure
Value of: image_to_move_to.empty()
  Actual: true
Expected: false

[  FAILED  ] StbImageValidationTest.MoveAssignmentOperator (0 ms)
[----------] 1 test from StbImageValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageValidationTest.MoveAssignmentOperator

 1 FAILED TEST


81% tests passed, 3 tests failed out of 16

Total Test time (real) =   0.05 sec

The following tests FAILED:
	 14 - StbImageValidationTest.Initialization (Failed)
	 15 - StbImageValidationTest.MoveConstructor (Failed)
	 16 - StbImageValidationTest.MoveAssignmentOperator (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
