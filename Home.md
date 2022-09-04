```
Author: niosus
Branch: name-annotator
Commit: ee44fc521b30925404cd404921a37722f49fc4e7
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ❌ |
| Hello World! | Print correct string | Build succeeded | ✅ |
|  |  | Print "Hello World!" | ✅ |
| Name annotator | Print correct string | Build succeeded | ✅ |
|  |  | Print "Hello World!" | ❌ |
|  |  | Style errors | ❌ |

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


<details><summary><b>Name annotator | Print correct string | Print "Hello World!"</b></summary>

**`stderr`**
```apiblueprint
terminate called after throwing an instance of 'std::out_of_range'
  what():  map::at
Aborted (core dumped)

```

**`stdout`**
```
Welcome to the name annotator program!
Please enter your name:
Please enter time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter an adjective:

Here is your description:

```

--------

</details>


<details><summary><b>Name annotator | Print correct string | Style errors</b></summary>

**`stderr`**
```apiblueprint
./name_annotator.cpp:18:  At least two spaces is best between code and comments  [whitespace/comments] [2]
./name_annotator.cpp:49:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]

```

**`stdout`**
```
Done processing ./name_annotator.cpp
Category 'whitespace/comments' errors found: 1
Category 'whitespace/ending_newline' errors found: 1
Total errors found: 2

```

--------

</details>

--------
With ❤️ from Homework Bot 🤖
