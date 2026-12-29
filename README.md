# Nutshell

A minimal Unix shell implementation built for the **42 School minishell** project. Nutshell replicates core bash behavior — tokenizing, parsing, and executing shell commands — written in C.

## Features

- Interactive prompt with command history (readline)
- Pipes (`|`) and logical operators (`&&`, `||`)
- I/O redirections: `<`, `>`, `>>`, `<<` (heredoc)
- Environment variable expansion (`$VAR`, `$?`)
- Subshell execution (`(...)`)
- Signal handling (`Ctrl-C`, `Ctrl-D`, `Ctrl-\`)

### Built-in Commands

| Command | Description |
| ------- | ----------- |
| `echo [-n]` | Print text to stdout |
| `cd <path>` | Change working directory |
| `pwd` | Print current working directory |
| `env` | Print environment variables |
| `export [name=value]` | Set environment variables |
| `unset <name>` | Remove environment variables |
| `exit` | Exit the shell |

## Architecture

```text
sources/
├── interface/      # Prompt loop, signal handling
├── tokenizer/      # Lexical analysis (input → token list)
├── parser/         # Grammar parsing (token list → AST)
├── executor/       # AST execution, I/O, pipes, fork
└── builtins/       # Built-in command implementations
```

The pipeline: **input → tokenizer → parser → AST → executor**

## Build & Run

Requires a C compiler (`cc`), `make`, and GNU Readline headers and library.

On macOS, install GNU Readline with Homebrew if needed:

```bash
brew install readline
```

With `brew` on your `PATH`, the Makefile finds the Homebrew Readline installation automatically.

```bash
make
./minishell
```

For a custom Readline installation, pass the directory containing its `include/` and `lib/` directories:

```bash
make READLINE_PREFIX=/path/to/readline
```

```bash
make clean    # remove object files
make fclean   # remove objects + binary
make re       # rebuild from scratch
```

## Known limitations

- **Quoted heredoc delimiters.** A quoted delimiter such as `E"O"F` is matched as `EOF`, but variables in the heredoc body still expand. For example, with `VALUE=expanded`, a body line containing `$VALUE` prints `expanded` where Bash prints the literal `$VALUE`. [#31](https://github.com/seonseo/Nutshell/issues/31)
- **Negative overflow in `exit`.** On macOS with a 64-bit `long`, `exit -9223372036854775809` returns status `0` where Bash reports a numeric argument error. [#35](https://github.com/seonseo/Nutshell/issues/35)

## Authors

- **damin**
- **seonseo**

Project description adapted from [Damin's README](https://github.com/nowead/Nutshell/blob/4aa242c754898db7735f6da33317f6c1e3406ecc/README.md).
