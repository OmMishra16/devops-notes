# Class 4 - Shell Scripting
**Date:** 3 Nov 2025

---

## Shell Basics

Shell scripting is essential for automating tasks in UNIX/Linux. Shell scripts are programs executed by the shell (command-line interpreter).

---

## Creating a Shell Script

1. Create a new file with `.sh` extension, e.g., `hello_world.sh`
2. Start with a shebang: `#!/bin/bash`
3. Add shell commands and logic

### Making it Executable
```bash
chmod +x filename.sh
./filename.sh
```

---

## Variables

- Define variables: `VARIABLE_NAME=value` (uppercase by convention)
- Access variables: `$VARIABLE_NAME`
- Read input: `read -p "Prompt: " VARIABLE`

Example:
```bash
USERNAME="JohnDoe"
echo $USERNAME
```

---

## Conditionals and Loops

### If Statement
```bash
if [ condition ]; then
    # commands
fi
```

- Use `-f <file>` to check if a file exists

### Loops
- `for` and `while` loops iterate over sequences or conditions

---

## File Permissions and Management

### Basic Commands
- `mkdir` - create directories
- `cd` - navigate directories
- `touch` or `cat > filename` - create files
- `ls`, `pwd`, `rm`, `cp`, `mv` - essential commands

### File Permissions
- Permissions for users, groups, and others
- Modified using `chmod`
- Notation: `rwx` = read, write, execute

### Access Control Lists (ACLs)
More granular permission settings compared to traditional chmod.

**Warning:** `rm -rf` removes directories recursively and forcefully - use with caution!

---

## String Manipulation

### Useful Commands
- `tr`, `sed`, `awk` for transforming text
- Uppercase: `echo $STRING | tr [a-z] [A-Z]`

### Find Command
Powerful for searching files based on patterns, types, attributes.
```bash
find <path> -name <pattern>
```

---

## Functions

Define reusable code blocks:
```bash
my_function() {
    # commands
}
```

Call by name: `my_function`

---

## User and Group Management

Shell scripts can automate user/group creation:
- `useradd` - create users
- `groupadd` - create groups
- Set default shells, welcome messages, permissions
