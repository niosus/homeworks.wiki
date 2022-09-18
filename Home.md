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
|  |  | Guess 1 out of 1 numbers | ❌ |
|  |  | Guess from many numbers | ❌ |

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


<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>

**`stderr`**
```apiblueprint
Timeout: command 'echo 1 1 n 1 | ./guessing_game' ran longer than 5.0 seconds
```

**`stdout`**
```
None
```

--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess from many numbers</b></summary>

**`stderr`**
```apiblueprint
Timeout: command 'echo 1 5 y 1 5 2 4 3 | ./guessing_game' ran longer than 5.0 seconds
```

**`stdout`**
```
None
```

--------

</details>

--------
With ❤️ from Homework Bot 🤖
