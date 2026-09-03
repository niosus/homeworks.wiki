```
Author: niosus
Branch: snake-game-project
Commit: 77b03841fd1ced7beda72aa27302769acb3f08dd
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
|  |  | Run your and validation tests | ✅ |
|  |  | Pixelate an image | ✅ |
| Homework 6 | Snake build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ❌ |

# Encountered errors

<details><summary><b>Example homework | Copy of the example (fill me) | Ls output test</b></summary>


**`Status code`** 127

**`stderr`**
```css
commands.sh: line 1: $'ls\r': command not found

```


--------

</details>


<details><summary><b>Homework 6 | Snake build | Run your tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/build
Test project /tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/build
    Start 1: Matrix.InitDefault
    Start 2: Vector2D.Init
1/5 Test #1: Matrix.InitDefault ...............   Passed    0.00 sec
    Start 3: Snake.Init
2/5 Test #2: Vector2D.Init ....................***Failed    0.00 sec
Running main() from /tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/build/_deps/googletest-src/googletest/src/gtest_main.cc
Note: Google Test filter = Vector2D.Init
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from Vector2D
[ RUN      ] Vector2D.Init
/tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/snake/core/vector_2d_test.cpp:11: Failure
Expected equality of these values:
  42
  vector_xy.x()
    Which is: 0

[  FAILED  ] Vector2D.Init (0 ms)
[----------] 1 test from Vector2D (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] Vector2D.Init

 1 FAILED TEST

    Start 4: World.Init
3/5 Test #3: Snake.Init .......................***Failed    0.00 sec
Running main() from /tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/build/_deps/googletest-src/googletest/src/gtest_main.cc
Note: Google Test filter = Snake.Init
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from Snake
[ RUN      ] Snake.Init
/tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/snake/game/snake_test.cpp:12: Failure
Expected equality of these values:
  snake.length()
    Which is: 0
  1

/tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/snake/game/snake_test.cpp:14: Failure
Expected equality of these values:
  snake.head_position().x()
    Which is: 0
  10

/tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/snake/game/snake_test.cpp:15: Failure
Expected equality of these values:
  snake.head_position().y()
    Which is: 0
  10

[  FAILED  ] Snake.Init (0 ms)
[----------] 1 test from Snake (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] Snake.Init

 1 FAILED TEST

    Start 5: Game.InitAndStopGame
4/5 Test #4: World.Init .......................   Passed    0.00 sec
5/5 Test #5: Game.InitAndStopGame .............***Failed    0.00 sec
Running main() from /tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/build/_deps/googletest-src/googletest/src/gtest_main.cc
Note: Google Test filter = Game.InitAndStopGame
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from Game
[ RUN      ] Game.InitAndStopGame
/tmp/homework_checker/snake_5e41d205a8232f0f4fbdde3ecd61fc09/snake/game/game_test.cpp:23: Failure
Expected equality of these values:
  game.score()
    Which is: 0
  1

[  FAILED  ] Game.InitAndStopGame (0 ms)
[----------] 1 test from Game (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] Game.InitAndStopGame

 1 FAILED TEST


40% tests passed, 3 tests failed out of 5

Total Test time (real) =   0.01 sec

The following tests FAILED:
	  2 - Vector2D.Init (Failed)
	  3 - Snake.Init (Failed)
	  5 - Game.InitAndStopGame (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
