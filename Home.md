```
Author: niosus
Branch: better-homework-5
Commit: 9c189ab8cf7d0f5f6e348855fc00806444f5e50c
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
|  |  | Inject and build validation tests | ❌ |

# Encountered errors

<details><summary><b>Example homework | Copy of the example (fill me) | Ls output test</b></summary>


**`Status code`** 127

**`stderr`**
```css
commands.sh: line 1: $'ls\r': command not found

```


--------

</details>


<details><summary><b>Homework 5 | Pixelator build | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/pixelated_image_test.cpp:1:10: fatal error: tui_pixelator/pixelated_image.hpp: No such file or directory
    1 | #include "tui_pixelator/pixelated_image.hpp"
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/pixelated_image_test.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/drawer_test.cpp:10:18: error: ‘PixelatedImage’ has not been declared in ‘pixelator’
   10 | using pixelator::PixelatedImage;
      |                  ^~~~~~~~~~~~~~
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/drawer_test.cpp: In member function ‘virtual void DrawerValidationTest_SetFromImage_Test::TestBody()’:
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/drawer_test.cpp:23:3: error: ‘PixelatedImage’ was not declared in this scope
   23 |   PixelatedImage image{Size{1, 2}};
      |   ^~~~~~~~~~~~~~
/tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/validation_tests/drawer_test.cpp:24:3: error: ‘image’ was not declared in this scope
   24 |   image.at(0, 0) = ftxui::Color::Black;
      |   ^~~~~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1404: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- ┌─ FTXUI options ─────────────────────
-- │ FTXUI_ENABLE_INSTALL     : ON
-- │ FTXUI_BUILD_EXAMPLES     : OFF
-- │ FTXUI_QUIET              : OFF
-- │ FTXUI_BUILD_DOCS         : OFF
-- │ FTXUI_BUILD_TESTS        : OFF
-- │ FTXUI_BUILD_TESTS_FUZZER : OFF
-- │ FTXUI_ENABLE_COVERAGE    : OFF
-- │ FTXUI_DEV_WARNINGS       : OFF
-- │ FTXUI_CLANG_TIDY         : OFF
-- └─────────────────────────────────────
-- Configuring done (0.2s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/tui_pixelator_9fa8931cd79bcc1cd68f99f5c0e7ee8b/build
[  2%] Built target gtest
[  9%] Built target screen
[ 11%] Built target gtest_main
[ 13%] Built target gmock
[ 15%] Built target stb_image_data_view
[ 17%] Built target drawer
[ 19%] Built target pixelate_image
[ 21%] Built target use_ftxui
[ 61%] Built target dom
[ 63%] Built target use_stb_image
[ 64%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o
[ 66%] Built target pixelate
[ 68%] Built target gmock_main
[ 92%] Built target component
[ 97%] Built target tui_pixelator_tests
[ 98%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/pixelated_image_test.cpp.o

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
