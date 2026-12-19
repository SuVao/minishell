# Minishell

A small Unix shell written in **C**, with a Readline-based interactive prompt.

## Features represented in the source

- Built-in commands: `cd`, `echo`, `env`, `exit`, `export`, `pwd`, and `unset`.
- Tokenisation and parsing, including quote handling and variable expansion.
- Command execution through an abstract syntax tree (AST).
- Input/output redirections and here-documents.
- Signal handling.
- File-descriptor management and cleanup routines.
- A bundled Libft utility library.

The exact supported syntax and edge-case behaviour depend on the current implementation.

## Build

### Requirements

- Linux or another compatible Unix-like environment.
- A C compiler and GNU Make.
- Readline development headers and library.

Build the executable:

```bash
make
```

## Run

```bash
./minishell
```

Enter shell commands at the prompt. Use `exit` to leave the shell.

## Make targets

```bash
make       # build minishell
make clean # remove object files
make fclean  # remove object files and executable
make re    # clean and rebuild
```

## Project structure

- `src/parser/`: tokenisation, quoting, operator detection, and expansion.
- `src/exec/`: AST creation and execution, command paths, redirections, and here-documents.
- `src/builtins/`: built-in commands.
- `src/signals/`: signal handling.
- `src/frees/`: memory cleanup helpers.
- `inc/minishell.h`: shared declarations.
- `libft/`: project utility library.

## Learning goals

Shell parsing, process execution, environment management, Unix file descriptors, signals, memory ownership, and modular C design.
