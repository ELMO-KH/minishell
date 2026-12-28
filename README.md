# Minishell

A small Unix shell written in C, modelled on Bash. It reads a command line, parses it, and runs it with pipes, redirections, environment variables and its own built-in commands.

Built by a team of two as part of the 42 curriculum at 1337 School.

```text
minishell$ export NAME=1337
minishell$ echo "Hello $NAME" | cat > out.txt
minishell$ cat < out.txt
Hello 1337
minishell$ ls /nope
ls: cannot access '/nope': No such file or directory
minishell$ echo $?
2
```

## Features

- **Commands:** runs programs found through `PATH`, or by relative or absolute path
- **Pipes:** `cmd1 | cmd2 | cmd3`
- **Redirections:** `<`, `>`, `>>` and heredocs with `<<`
- **Variables:** expands `$NAME` and `$?`, the exit status of the last command
- **Quotes:** single quotes keep text literal, double quotes still expand variables
- **Heredoc expansion:** variables are expanded unless the delimiter is quoted
- **History:** browse previous commands with the arrow keys
- **Signals:** `Ctrl-C` gives a new prompt, `Ctrl-D` exits, `Ctrl-\` is ignored at the prompt

### Built-in commands

| Command | What it does |
| --- | --- |
| `echo` | Prints text, with the `-n` option |
| `cd` | Changes directory |
| `pwd` | Prints the current directory |
| `export` | Sets variables, or lists them when called alone |
| `unset` | Removes variables |
| `env` | Prints the environment |
| `exit` | Leaves the shell, with an optional exit status |

## Getting started

You need a C compiler, `make` and the GNU Readline development files. On Debian or Ubuntu:

```bash
sudo apt install build-essential libreadline-dev
```

Then build and run:

```bash
git clone https://github.com/ELMO-KH/minishell.git
cd minishell
make
./minishell
```

Minishell is interactive only, so it must be started from a terminal.

| Make target | Result |
| --- | --- |
| `make` | Builds `minishell` |
| `make clean` | Removes object files |
| `make fclean` | Removes object files and the binary |
| `make re` | Rebuilds from scratch |

## How it works

```text
input line
   │
   ▼
Lexer ──▶ tokens (words, pipes, redirections)
   │
   ▼
Expansion ──▶ variables replaced, quotes removed
   │
   ▼
Parser ──▶ linked list of commands
   │
   ▼
Heredocs ──▶ input saved to temporary files
   │
   ▼
Executor ──▶ single built-in: runs in the shell process
             anything else: fork, redirect, execve
```

A built-in used on its own runs inside the shell process, because `cd`, `export` and `unset` must change the shell itself. In a pipeline, each command runs in its own child process, and the shell keeps the exit status of the last one.

## Project structure

```text
.
├── includes/           Shared types and function prototypes
├── libft/              Our own C utility library
└── srcs/
    ├── main.c          Prompt loop
    ├── parcing/        Lexer, expansion, parser and heredocs
    └── execution/      Executor, pipes, redirections, signals and environment
        └── builtin/    Built-in commands
```

## Limitations

Minishell covers a subset of Bash. It does not support `&&`, `||`, `;`, wildcards such as `*`, `export NAME+=value`, or running script files.

## Authors

- [Elmostafa Khartiti](https://github.com/ELMO-KH)
- [Ayoub Ouahidi](https://github.com/ayoubouahidi)
