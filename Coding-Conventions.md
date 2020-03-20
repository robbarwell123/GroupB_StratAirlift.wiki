# Coding Conventions

The coding conventions used in this project we initial specified by Prof Ruiz of SYSC5709 at Carleton University as part of the project requirements and extended with additional requirements by the project team members.

* [As Defined by Project Requirements](#as-defined-by-project-requirements)
* [Extended by Project Team](#extended-by-project-team)
* [Doxygen](#doxygen)

## As Defined by Project Requirements

1. Variables and function names:
   1. All variable and function names shall use snake style (i.e. lower-case letters, numbers, and underscores).
   2. Names should be self-explanatory.
   3. Example: `int size_array.`
2. Constants:
 1. All constant names shall use capital letters with "_" separator.
 2. Example: `int SIZE`, `#define PI 3.14`
3. Indentation shall use 4 spaces and not tabs.
4. If statements:
   1. Always use curly brackets, even if there is only 1 statement.
   2. Start curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column where the if begins.  Example:
```
if (value == 1) {
    value = 2;
}
```
5. Place constants on the right hand side (RHS) in equality/inequality checks. Example: `value == 1`
6. Order of function parameters shall be: Inputs, Inputs & Outputs, Outputs.
7. Lines should be less than 80 characters (approx. and indentation does not count towards the 80 characters)
8. File names:
   1. Use the .h extension for header files.
   2. Use the .c for source files.
   3. The names of files shall be lowercase without spaces to avoid OS conflicts.
9. Avoid using global variables.
10. Looping
    1. Use the simplest and more readable form.
    2. Always use curly brackets, even if there's only 1 statement.
    3. Start curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column as the first letter of the starting curly bracket.
11. Nesting: following the same criteria as open and close brackets for if statements and loops.
12. Soft-Coding preferred over Hard-Coding.
13. All files shall have header guards
```
#ifndef __MY_HEADER__
#define __MY_HEADER__
...
#endif // __ MY_HEADER__
```
14. Every file shall include all required headers.
15. Use 0 for integers, 0.0 for reals, NULL for pointers, and '\0' for chars.

## Extended by Project Team

1. Typedef shall be used for all structures.
2. The following pre/post fixes will be used:
   1. Pointers shall start with p_
   2. Pointers to pointers shall start with pp_
   3. Global variables shall start with g_
   4. Typedef structures shall end with _t
3. Files shall use unix line endings.

## Doxygen

1. Doxygen comments shall start with /**
