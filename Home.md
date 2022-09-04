```
Author: niosus
Branch: name-annotator
Commit: 7b3771088aacf9334b9a5ca158ea052307dac32d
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
|  |  | Fortune telling checks out for me in autumn | ❌ |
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


<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for me in autumn</b></summary>

**`stderr`**
```apiblueprint
Given input: ''
Your output 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
I, the clever coding beast that finds errors quicker than the compiler'
Expected output: 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
I, the fearless coding beast that finds errors quicker than the compiler'
```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
I, the clever coding beast that finds errors quicker than the compiler

```

--------

</details>


<details><summary><b>Homework 2 | Fortune teller | Style errors</b></summary>

**`stderr`**
```apiblueprint
./fortune_teller.cpp:18:  At least two spaces is best between code and comments  [whitespace/comments] [2]

```

**`stdout`**
```
Done processing ./fortune_teller.cpp
Category 'whitespace/comments' errors found: 1
Total errors found: 1

```

--------

</details>

--------
With ❤️ from Homework Bot 🤖
