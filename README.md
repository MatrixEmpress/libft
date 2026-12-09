*This project has been created as part of the 42 curriculum by nmoujahi.*

# Libft

** My first C library -- learning the fundamentals by rebuilding them. **

## Table of contents

- [About the project](#about-the-project)
- [Objectives](#objectives)
- [Features](#features)
- [Project structure](#project-structure)
- [Requirements](#requirements)
- [Compilation](#compilation)
- [Usage](#usage)
- [Testing](#testing)
- [Resources](#resources)
- [Author](#author)
- [Final Thoughts](#final-thoughts)

# Description
## About the project

Libft is an individual project from the 42 curriculum, completed at 1337. It introduces the fundamentals of C programming by challenging students to reimplement a collection of standard C library functions and develop additional utility functions.

Instead of relying entirely on existing functions, the goal is to understand how they work internally and reproduce their behavior through my own implementations.

The result is a reusable static library called 'libft.a', which can be linked to future C projects.

For me, this project represents an important first step toward understanding memory management, pointers, strings, compilation, and the foundations of software development in C.

## Objectives

The main objectives of this project are to:

- Understand the behavior of standard C library functions.
- Improve my understanding of pointers and memory addresses.
- Learn to allocate, manipulate, and release dynamic memory.
- Handle strings and raw memory safely.
- Understand the compilation process and static libraries.
- Organize code using header files and source files.
- Automate compilation with a Makefile.
- Follow the 42 Norm and develop good programming habits.
- Learn to identify edge cases and debug unexpected behavior.

## Features

The library is divided into several categories of functions.

### 1. Character Functions

Functions for checking and converting individual characters.

Examples: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, and `ft_tolower`.

### 2. String Functions

Functions for measuring, searching, comparing, and manipulating strings.

Examples: `ft_strlen`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, and `ft_strdup`.

### 3. Memory Functions

Functions for working directly with memory blocks.

Examples: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, and `ft_calloc`.

### 4. Additional String Utilities

Utility functions that help create and manipulate strings.

Examples: `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, `ft_strmapi`, and `ft_striteri`.

### 5. Conversion and Output Functions

Functions for converting values and writing data to file descriptors.

Examples: `ft_atoi`, `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, and `ft_putnbr_fd`.

### 6. Linked List Functions 

This part introduces singly linked lists and dynamic data structures.

Examples: `ft_lstnew`, `ft_lstadd_front`, `ft_lstsize`, `ft_lstlast`, `ft_lstadd_back`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, and `ft_lstmap`.

## Project structure

A typical Libft project can be organized as follows:

```text
libft/
├── libft.h
├── Makefile
├── ft_*.c
└── README.md
```

- `libft.h`: Contains the function prototypes and required declarations.
- `ft_*.c`: Contains the implementations of the library functions.
- `Makefile`: Automates compilation and library generation.
- `README.md`: Documents the project  and its usage.

The exact file structure may vary depending on the organization of the source code.

# Instructions

## Requirements

To compile the library, the following tools are required:

- A C compiler, such as `cc` or `gcc`.
- `make`, to execute the build rules.
- A Unix-like environment, such as Linux or macOS.

The compilation flags commonly required by the 42 curriculum are:

```bash
-Wall -Wextra -Werror
```

These flags enable common warnings and treat warnings as errors.

## Compilation

### 1. Clone the repository

If the project is hosted on a Git repository:

```bash
git clone <your_repository_url>
cd libft
```

Replace `<your_repository_url>` with the actual repository URL.

If the source code is already on your computer, simply navigate to the project directory.

### 2. Compile the library

Run:

```bash
make
```

If compilation succeeds, the Makefile should generate the static library:

```text
libft.a
```

### 3. Available Makefile rules

| Command | Description |
|---|---|
| `make` | Compiles the library |
| `make clean` | Removes object files |
| `make fclean` | Removes object files and the compiled library |
| `make re` | Performs a clean rebuild |

These commands assume that the corresponding rules exist in the project's Makefile.

## Usage

Once compiled, the library can be reused in another C program.

### Example

Create a file named `main.c`:

```c
#include "libft.h"
#include <stdio.h>

int main(void)
{
    char    *message;
    size_t  length;

    message = ft_strdup("Hello, 1337!");
    if (!message)
        return (1);

    length = ft_strlen(message);
    printf("Message: %s\n", message);
    printf("Length: %zu\n", length);

    free(message);
    return (0);
}
```

This example uses `ft_strdup` to duplicate a string and `ft_strlen` to calculate its length. The allocated memory is released with `free`.

### Compile the example

```bash
cc -Wall -Wextra -Werror main.c  -o program
```

### Run the program

```bash
./program
```

Expected output:

```text
Message: Hello, 1337!
Length: 12
```

This example assumes that `ft_strdup` and `ft_strlen` are implemented in the library and declared in `libft.h`.

## Testing

Testing is an important part of the development process. Each function should be checked against its expected behavior, including normal inputs, boundary values, and error cases where applicable.

Useful checks include:

- Testing empty strings and zero-length operations.
- Testing positive and negative integers where relevant.
- Checking behavior with null pointers where the function's contract permits them.
- Verifying memory allocation failures where applicable.
- Comparing the behavior of reimplemented functions with the corresponding standard functions when their behavior is defined.
- Checking for memory leaks and invalid memory accesses.
- Rebuilding the project after cleaning the generated files.

Example compilation check:

```bash
make fclean
make
```

Optional external testers can help identify edge cases, but their results do not replace understanding the code or following the official project requirements.

# Resources

## Resources

- [cppreference](https://en.cppreference.com/index.php) : C Library — Documentation of the C standard library.
- [The C Textbook (PDF)](https://www-personal.acfr.usyd.edu.au/tbailey/ctext/ctext.pdf): The C Textbook (PDF) — A reference for learning the C programming language.
- [Zeste de Savoir](https://zestedesavoir.com/tutoriels/755/le-langage-c-1/): Le langage C — French tutorial introducing the C programming language.

## Author

**Login:** [nmoujahi]

**School:** 1337 — 42 Network

**Project:** Libft

## Final Thoughts

Libft is more than a collection of functions. It is an opportunity to understand what happens behind familiar operations and to build a solid foundation in C programming.

Every function brings a new challenge, from handling pointers to managing memory and understanding edge cases.

This project is the beginning of a learning journey: writing code, making mistakes, debugging, and gradually becoming a more independent programmer.

## AI Usage

AI tools, were used as learning and documentation assistance during this project.