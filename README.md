# Python Assignment 1: Data Structures -- Strings & Tuples

## Project Overview

This project contains the solution to **Python Assignment 1** in the
Jupyter Notebook `Python_first_assignment.ipynb`.

The notebook works through three main sections, in this order:

1.  String concatenation, indexing and slicing
2.  String methods
3.  Tuple creation, concatenation, repetition and access

The README follows the notebook from its first code cell to its last
populated code cell. The notebook also contains two empty code cells at
the end.

## Requirements

-   Python 3
-   Jupyter Notebook or JupyterLab

The notebook uses Python's built-in functionality and does not require
additional third-party packages.

## Running the Notebook

1.  Download or clone the project files.

2.  Open a terminal in the project directory.

3.  Start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

4.  Open `Python_first_assignment.ipynb`.

5.  Run the populated cells in order.

6.  When the first cell asks for a name, enter a name of your choice.

------------------------------------------------------------------------

## Notebook Walkthrough

### Part 1 -- String Concatenation, Indexing and Slicing

#### 1.1 String Concatenation

The first code cell defines three strings:

-   `string1` contains `Hello`.
-   `string2` receives a name from the user through `input()`.
-   `string3` contains `, welcome to Python programming`.

The `+` operator joins these strings into `concat_string`, which is then
printed.

**Notebook code:**

``` python
string1 = 'Hello';
string2 = input("Enter your name: ");
string3 = ", welcome to Python programming";
concat_string = string1+" "+string2+string3;
print(concat_string);
```

**Sample output** (using the name `Nandu`):

``` text
Enter your name: Nandu
Hello Nandu, welcome to Python programming
```

#### 1.2 String Indexing and Slicing

The same code cell continues to perform the following operations on
`concat_string`.

  ------------------------------------------------------------------------------------------------------------
  Task                    Notebook expression                                          Purpose
  ----------------------- ------------------------------------------------------------ -----------------------
  First character         `concat_string[0]`                                           Gets the character at
                                                                                       index 0

  Last character          `concat_string[-1]`                                          Gets the final
                                                                                       character

  First five characters   `concat_string[:5]`                                          Slices from the
                                                                                       beginning up to, but
                                                                                       not including, index 5

  Last eleven characters  `concat_string[-11:]`                                        Gets the final eleven
                                                                                       characters

  Reverse the string      `concat_string[::-1]`                                        Reads the string in
                                                                                       reverse using a step of
                                                                                       -1

  Extract `Python`        `concat_string[start_index : start_index + len("Python")]`   Uses the located
                                                                                       starting position and
                                                                                       the length of the word
  ------------------------------------------------------------------------------------------------------------

The notebook locates the word `Python` with `find()` and then extracts
it using slicing:

``` python
start_index=concat_string.find("Python");
extracted_word=concat_string[start_index : start_index + len("Python")];
print(extracted_word);
```

**Complete sample output for this part** (using `Nandu`):

``` text
Hello Nandu, welcome to Python programming
H
g
Hello
programming
gnimmargorp nohtyP ot emoclew ,udnaN olleH
24
Python
```

The value `24` is the starting index returned by `find("Python")` for
this sample greeting. A different name may change the index and the
reversed greeting.

------------------------------------------------------------------------

### Part 2 -- String Methods

The second populated code cell creates the following string:

``` python
strM = "Python beginner tutorial";
```

It then performs five string operations.

  ------------------------------------------------------------------------------------------------------------
  Task                    Method                                        Result
  ----------------------- --------------------------------------------- --------------------------------------
  Convert to uppercase    `strM.upper()`                                `PYTHON BEGINNER TUTORIAL`

  Convert to lowercase    `strM.lower()`                                `python beginner tutorial`

  Capitalize the sentence `strM.capitalize()`                           `Python beginner tutorial`

  Count lowercase `t`     `strM.count('t')`                             `3`

  Replace `Python`        `strM.replace("Python","Machine Learning")`   `Machine Learning beginner tutorial`
  ------------------------------------------------------------------------------------------------------------

**Notebook code:**

``` python
strM = "Python beginner tutorial";

#Convert the sentence to uppercase
print(strM.upper());

#Convert the sentence to lowercase.
print(strM.lower());

#Use Capitalize and return the sentence to the original input form.
print(strM.capitalize());

#Count the total number of occurrences of character ‘t’ in the string.
print(strM.count('t'));

#Replace all occurrences of “Python” with “Machine Learning” in the input string
print(strM.replace("Python","Machine Learning"));
```

**Notebook output:**

``` text
PYTHON BEGINNER TUTORIAL
python beginner tutorial
Python beginner tutorial
3
Machine Learning beginner tutorial
```

------------------------------------------------------------------------

### Part 3 -- Tuples: Creation, Concatenation, Repetition and Access

The third populated code cell creates two tuples:

``` python
tuple1 = (10, 20, 30);
tuple2 = (40, 50, 60);
```

It then performs the following operations.

#### 3.1 Concatenate the tuples

The `+` operator combines `tuple1` and `tuple2`, and the result is
stored in `t_combine`.

``` python
t_combine = tuple1+tuple2;
print(t_combine);
```

Output:

``` text
(10, 20, 30, 40, 50, 60)
```

#### 3.2 Repeat the combined tuple three times

The `* 3` operation repeats all elements of `t_combine` three times.

``` python
print(t_combine*3)
```

Output:

``` text
(10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60)
```

#### 3.3 Access the third element

The expression `t_combine[2]` accesses the third element. Python tuple
indexing starts at zero.

``` python
print(t_combine[2]);
```

Output:

``` text
30
```

#### 3.4 Access the first three elements

The slice `t_combine[:3]` returns the first three elements.

``` python
print(t_combine[:3])
```

Output:

``` text
(10, 20, 30)
```

#### 3.5 Access the last three elements

The slice `t_combine[-3:]` returns the last three elements.

``` python
print(t_combine[-3:]);
```

Output:

``` text
(40, 50, 60)
```

**Complete notebook code for the tuple section:**

``` python
tuple1 = (10, 20, 30);
tuple2 = (40, 50, 60);

#Concatenate the two tuples and store it in “t_combine”
t_combine = tuple1+tuple2;
print(t_combine);

#Repeat the elements of “t_combine” 3 times
print(t_combine*3)

#Access the 3rd element from “t_combine”
print(t_combine[2]);

#Access the first three elements from “t_combine”
print(t_combine[:3])

#Access the last three elements from “t_combine”
print(t_combine[-3:]);
```

**Complete output:**

``` text
(10, 20, 30, 40, 50, 60)
(10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60)
30
(10, 20, 30)
(40, 50, 60)
```

------------------------------------------------------------------------

## Concepts Covered

By completing the notebook, the following Python concepts are practiced:

-   Assigning values to variables
-   Accepting user input with `input()`
-   Displaying results with `print()`
-   Joining strings with the `+` operator
-   Positive and negative string indexing
-   String slicing and reversing
-   Finding text with `find()`
-   Measuring string length with `len()`
-   Using `upper()`, `lower()`, `capitalize()`, `count()` and
    `replace()`
-   Creating tuples
-   Concatenating tuples with `+`
-   Repeating tuples with `*`
-   Accessing tuple elements with indexing and slicing

## Notebook Structure

The supplied notebook contains five code cells:

-   **Cell 1:** String concatenation, indexing and slicing.
-   **Cell 2:** String methods.
-   **Cell 3:** Tuple operations.
-   **Cells 4 and 5:** Empty code cells in the supplied notebook.

## Project Files

The project may include the following supporting files alongside the
notebook:

-   `Python_first_assignment.ipynb` -- the executable Jupyter Notebook
    solution.
-   `Python Funda Assignment 1_ Data Structures - Strings & Tuples (1).pdf`
    -- the original assignment brief.
-   `Python_Assignment_1_Documentation.docx` -- the formatted Word
    documentation.

## Conclusion

The notebook progresses from basic string construction to string
indexing and slicing, then applies common string methods. It finishes by
demonstrating tuple concatenation, repetition, indexing and slicing. Run
the populated notebook cells in order to reproduce the results.

## Author

Add your name here.
