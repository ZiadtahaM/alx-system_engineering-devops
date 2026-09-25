# ALX System Engineering & DevOps Foundations

POSIX shell scripting, file system permission management, input/output redirections, and process environment expansions.

```mermaid
graph TD
    CLI[User Command Line / Shell] --> Parser[Command Parser & Tokenizer]
    Parser --> Env[Variable Expansions: PATH, HOME, Custom]
    Parser --> Redir[I/O Redirections: stdin 0, stdout 1, stderr 2]
    Parser --> Perms[File System Permissions: chmod, chown, SUID]
    Redir --> Pipes[IPC Pipelines: '|']
```

## Module Overview

- **`0x00-shell_basics`**: Core POSIX navigation, inode inspection, directory trees, and file lifecycle commands.
- **`0x01-shell_permissions`**: Octal and symbolic permission manipulation (`chmod`), ownership reassignment (`chown`), and privilege escalation security boundaries.
- **`0x02-shell_redirections`**: Standard streams management (`<`, `>`, `>>`, `2>`, `&>`), pipeline composition (`|`), and stream filters (`grep`, `tr`, `sort`, `uniq`).
- **`0x03-shell_variables_expansions`**: Shell parameters, environment inheritance, subshell execution, and arithmetic expansions (`$((...))`).

## Standards

All scripts are written in standard Bourne/POSIX shell or Bash with strict shebang declarations (`#!/bin/bash`) and execute without warnings under `shellcheck`.
