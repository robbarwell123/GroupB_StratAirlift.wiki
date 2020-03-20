# Coding Conventions

The coding conventions used in this project we initial specified by Prof Ruiz of SYSC5709 at Carleton University as part of the project requirements and extended with additional requirements by the project team members.

* [As Defined by Project Requirements](as_defined_by_project_requirements)
* [Extended by Project Team](extended_by_project_team)
* [Doxygen](doxygen)

## As Defined by Project Requirements

1. Variables and function names:
 a. All variable and function names should be snake style (i.e. lower-case letters and numbers and underscore)
 b. Names should be self-explanatory
 c. Example: int size_array
2. Constants:
 a. All capital letters with "_" separator.
 b. Example: int SIZE, #define PI 3.14
3. Indentation: 4 spaces
4. If statements:
 a. Always use curly brackets, even if there's only 1 statement.
 b. Starting curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column where the if begins. Example:
if (value == 1) {
 value = 2;
}
5. Constants on RHS in equality/inequality check. Example: value == 1
6. Order of function parameters: Inputs, Inputs&Outputs, Outputs.
7. Lines < 80 characters (approx. and indentation does not count towards the 80 characters)
8. File names:
 a. Use the .h extension for header files.
 b. Use the .c for source files.
 c. The names of the files must be lowercase without spaces to avoid OS conflicts.
9. Avoid using global variables
10. Looping
 a. Use the simplest and more readable form.
 b. Always use curly brackets, even if there's only 1 statement.
 c. Starting curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column as the first letter of the starting curly bracket.
11. Nesting: following the same criteria as open and close brackets for if statements and loops
12. Soft-Coding preferred over Hard-Coding
13. All files must have header guards
#ifndef __MY_HEADER__
#define __MY_HEADER__
...
#endif // __ MY_HEADER__
14. Every file must include all other headers it needs
15. Use 0 for integers, 0.0 for reals, NULL for pointers, and '\0' for chars

## Extended by Project Team

## Doxygen