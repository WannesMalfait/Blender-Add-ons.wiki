This document provides a more technical documentation of the repository.
It is aimed at people looking to contribute.

## Creating a pull request

If it is a small change, you can edit the file through the GitHub interface and create a pull request that way.
For bigger changes you will probably want to be able to edit files locally on your machine.
For this, you can use the following steps.

1. Clone the repository: `git clone https://github.com/WannesMalfait/Blender-Add-ons.git`
1. Fork the repository on GitHub, and set it to a remote: `git remote add me https://github.com/<username>/Blender-Add-ons.git`. Replace `<username>` with your GitHub username, and change `me` to the name you want your fork to have.
1. Create and checkout a new branch for the changes you want to make: `git checkout -b my-awesome-feature main`.
1. Make the changes you want and commit them `git commit file1 file2`
1. Push changes to your fork: `git push me my-awesome-feature`.
1. On the GitHub website you should now be able to see a button to create a pull request.

### Updating a pull request

If you later want to make some additional changes you can do so as follows:
```
git pull                         # Get the latest changes from the upstream repository
git checkout my-awesome-feature
git merge main                   # Merge with main to ensure you get the latest changes 
git commit file3 file4           # Add new commit
git push me my-feature           
```

## Math Formula

Since the math formula add-on is quite big, I have set up some CI (continuous integration) and tests to try and prevent things from just breaking.

### Formatting and type checking

The add-on is formatted using the [black formatter]( https://github.com/psf/black ) with default settings.
Additionally, [ mypy ]( https://github.com/python/mypy ) is used to type check code.
Set these up for your editor of choice to ensure the CI will accept your PR.
For `mypy` you should also install [fake-bpy-module]( https://github.com/nutti/fake-bpy-module ) to ensure you get type hints.

### Tests

Once you are done with your changes, you can run
```
/path/to/blender -b -P /path/to/Blender-Add-ons/math_formula/tests/run_tests.py --factory-startup
```
from the repository to run all tests.
- The first part is the path to the location of your blender executable/binary. See [here]( https://docs.blender.org/manual/en/4.0/advanced/command_line/launch/index.html ) for more details on how to run blender from the command line on your OS.
- The `-b` tells blender to run in the background.
- The `-P` tells blender to execute the following Python script.
- The next part is the path to `run_tests.py` in the repository.
- Finally, we add `--factory-startup` to ensure that the test is run in the default configuration of blender.

If all tests pass, you are good to go :slightly_smiling_face:

#### What is tested?

1. All the `custom_implementations` are reloaded.
1. For each file in the `tests` directory, the code is run both for the shader and the geometry nodes editor.
1. The output node tree is compared against the known "correct" output node tree. In this way, regressions can be quickly spotted.

### How the add-on works

To understand how the add-on works let us run through everything that happens under the hood, in a typical use-case.

1. The user presses <kbd> Alt </kbd> + <kbd> F </kbd>.
1. This causes the `invoke` method of `MF_OT_type_math_formula_then_add_nodes` in `main.py` to be called.
1. This function sets up the editor, tells blender that it should start drawing the editor on screen, and tells blender that this operator will be running `modal`, i.e. the operator isn't done yet at the end of this function.
1. We now enter the `modal` method of the same class. This one is responsible for handling all the keyboard inputs and handing them over to the editor, or starting other logic. This method is only run whenever an "event" happens. So, if the user doesn't move the mouse or use the keyboard, this method will not run.
1. For example, if the user now presses "0" this will be passed to the editor via the `add_char_after_cursor` method. The editor code is located in `editor.py`.
1. Let us assume that the user ended up typing `x = sin(4 + 5 * 6);`, and now confirms this by pressing <kbd> Ctrl </kbd> + <kbd> Enter </kbd>.
1. At this point we try and compile the formula, and show any errors to the user if compilation failed.
1. To compile the formula the following "pipeline" is followed.
```mermaid
graph LR;
Source{Source} --> S[Scanner];
S -->|tokens| P[Parser];
P -->|AST| T[Type Checker];
T -->|Typed AST| C[Compiler];
C -->|operations| I[Interpreter];
I -->|Node Tree| NP[Node Positioner];
NP --> FNT[Final Node Tree];
```
Let us go over each of these in more detail.
#### Scanner

The scanner is located in `scanner.py`.
The scanner is responsible for turning raw source code into a series of predefined tokens. Each token corresponds to a specific part of the source code. In order to pass this stage, the code can't contain any invalid characters. In our case the scanner would produce the following list of tokens from the source `x = sin(4 + 5 * 6);`:
```
[[x, IDENTIFIER], [=, EQUAL], [sin, IDENTIFIER], [(, LEFT_PAREN], [4, INT], [+, PLUS], [5, INT], [*, STAR], [6, INT], [), RIGHT_PAREN], [;, SEMICOLON]]
```

#### Parser

The parser is located in `mf_parser.py` (`parser` is a built-in python module).
The parser is responsible for turning the stream of tokens into an AST (abstract syntax tree). This means that the code needs to have correct **syntax** to pass this stage. For our example, the stream of tokens from our example would be turned into the following AST:
```
Module(
.body=[
..Assign(
...targets=[
....Name(id='x')],
...value=Call(
....func=Name(id='sin'),
....pos_args=[
.....BinOp(
......left=Constant(value=4, type=<DataType.INT: 3>),
......op=Add(),
......right=BinOp(
.......left=Constant(value=5, type=<DataType.INT: 3>),
.......op=Mult(),
.......right=Constant(value=6, type=<DataType.INT: 3>)))],
....keyword_args=[]))])
```

To make it a bit easier to understand, here is a graphical representation of the AST:
```mermaid
graph TD;
    Module -->|body| Assign;
    Assign -->|targets| Name;
    Name -->|id| 'x';
    Assign -->|value| Call;
    Call -->|func| fName[Name];
    fName -->|id| 'sin';
    Call -->|pos_args| BinOp;
    BinOp -->|left| Constant4[Constant];
    BinOp -->|op| Add["Add()"];
    Constant4 -->|value| 4;
    Constant4 -->|type| int4[int];
    BinOp -->|right| BinOp2[BinOp];
    BinOp2 -->|left| Constant5[Constant];
    Constant5 -->|value| 5;
    Constant5 -->|type| int5[int];
    BinOp2 -->|op| Mult["Mult()"];
    BinOp2 -->|right| Constant6[Constant];
    Constant6 -->|value| 6;
    Constant6 -->|type| int6[int];
```

As you can see, the AST contains a lot more information on how to run the program, than the stream of tokens does. It has used correct operator precedence for the expression `4 + 5 * 6`, i.e. it knows that multiplication comes before addition.

#### Type Checker

TODO!

#### Compiler

TODO!

#### Interpreter

TODO!