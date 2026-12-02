# Linux Basics: Day 2

**Topics:** Command structure, navigation, file operations, paths, and common errors.

## Contents

- [Command structure](#command-structure)
- [Moving around](#moving-around)
- [Working with files](#working-with-files)
- [Paths](#paths)
- [Common errors](#common-errors)
- [Learning status](#learning-status)

## Command structure

Most Linux commands follow this pattern:

```bash
command  option  argument
ls       -l      /var/log
```

- **Command:** the action to perform (`ls`).
- **Option:** changes how the command works (`-l`).
- **Argument:** the file or directory to act on (`/var/log`).

Use spaces between the command, options, and arguments. For example, `ls -l` is valid; `ls-l` is treated as a different command.

## Moving around

Linux commands help you answer three basic questions:

| Question | Command | Meaning |
|---|---|---|
| Where am I? | `pwd` | Print the current working directory |
| What is here? | `ls` | List files and directories |
| How do I move? | `cd` | Change directory |

### Common `ls` options

| Option | Purpose |
|---|---|
| `-l` | Long listing: permissions, owner, size, and date |
| `-a` | Include hidden files and directories |
| `-h` | Show file sizes in a readable format (for example, `4.0K`) |
| `-t` | Sort by modification time, newest first |
| `-r` | Reverse the sort order |
| `-1` | Display one entry per line |
| `-R` | List directories recursively, including their contents |

Examples:

```bash
ls -lah       # Long listing, including hidden files, readable sizes
ls -ltr       # Long listing, oldest entries first
ls /var/log   # List a directory without changing into it
```

### `cd`, `mkdir`, and `touch`

```bash
cd name          # Enter a directory
cd ..            # Move up one directory
cd               # Return to your home directory
cd -             # Return to the previous directory
mkdir -p a/b/c   # Create nested directories
touch file.txt  # Create an empty file if it does not exist
```

Press **Tab** to autocomplete file and directory names. If autocomplete does not work, check the spelling and your current directory with `pwd` and `ls`.

## Working with files

### Write, append, read, copy, and move

| Command | Purpose |
|---|---|
| `>` | Write output to a file, replacing its existing content |
| `>>` | Append output to the end of a file |
| `cat` | Display file content |
| `cp` | Copy files; the original remains |
| `mv` | Move or rename files and directories |

Examples:

```bash
echo "hello" > a.txt       # Create or overwrite a.txt
echo "world" >> a.txt      # Append to a.txt
cat a.txt                  # Display the file
cp a.txt backup.txt        # Copy the file
mv a.txt notes.txt         # Rename the file
mv notes.txt /tmp/         # Move the file
cp -r source_dir backup_dir # Copy a directory and its contents
```

### Delete files and directories

| Command | Purpose |
|---|---|
| `rmdir folder` | Remove an empty directory |
| `rm -i file` | Ask for confirmation before deleting a file |
| `rm file` | Delete a file without confirmation |
| `rm -r folder` | Delete a directory and its contents recursively |

**Safety:** Check the files before using wildcards or recursive deletion.

```bash
ls *.txt       # Review matching files first
rm -i *.txt    # Confirm each deletion
```

Avoid `rm -rf` unless you fully understand the path and consequences. Never run `rm -rf /`.

## Paths

A path identifies the location of a file or directory.

- **Absolute path:** the complete path, starting with `/`. It works regardless of the current directory.
- **Relative path:** a path interpreted from the current directory. It does not start with `/`.

### Path shortcuts

| Shortcut | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `-` | Previous directory when used with `cd` |

### Example: current directory is `/home/deepu/lesson1`

| Goal | Absolute path | Relative path |
|---|---|---|
| Access `a.txt` | `/home/deepu/lesson1/a.txt` | `a.txt` |
| Go to `demo` | `/home/deepu/demo` | `../demo` |
| Go to `/etc` | `/etc` | `../../../etc` |

Use absolute paths in scripts and scheduled tasks when a predictable location is important. Relative paths are convenient for commands run from a known directory. Check a relative path before using it:

```bash
ls ../demo
```

## Common errors

| Error | Possible reason | What to check |
|---|---|---|
| `command not found` | Typo, incorrect spacing, or command not installed | Check spelling and spaces; verify the command is installed |
| `No such file or directory` | Path or name is incorrect | Run `pwd` and `ls`; check the path |
| `Permission denied` | Current user lacks required permission | Check permissions with `ls -l`; use `sudo` only when appropriate |
| `Directory not empty` | `rmdir` was used on a directory containing files | Check its contents; use `rm -r` only if deletion is intended |
| `invalid option` | Unsupported option for that command | Check `cmd --help` or the command's manual page |

**Note:** When `sudo` asks for a password in the terminal, the characters will not appear as you type. This is normal.

## Learning status

### Completed

- **Navigation:** `pwd`, `ls`, `cd`, `mkdir`, `touch`
- **File operations:** `echo`, `cat`, `cp`, `mv`, `rm`, `rmdir`
- **Paths:** Absolute and relative paths
- **Practice:** Completed

### Next learning topics

| # | Topic | What to learn |
|---|---|---|
| 4 | Linux file system structure | Purpose of `/etc`, `/var`, `/home`, `/opt`, and `/proc` |
| 5 | File types and links | File types; hard links vs. symbolic (soft) links |
| 6 | Pipes and redirection | Connect commands and redirect input/output |
| 7 | Users and groups | User and group management, passwords |
| 8 | Ownership and permissions | File ownership, permission types, and changing permissions |
| 9 | Processes | View, monitor, and manage running processes |
