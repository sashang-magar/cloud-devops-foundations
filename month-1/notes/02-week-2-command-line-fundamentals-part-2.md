# 1 Command Flags and Options

Flags modify how a command behaves or displays information.

## Common Examples

| Command | Purpose |
|---|---|
| `ls` | List files |
| `ls -l` | Detailed listing |
| `ls -a` | Show hidden files |
| `ls -lah` | Detailed listing, hidden files, human readable sizes |

## Short vs Long Options
- Short: `ls -a`
- Long: `ls --all`

Both show hidden files.

**Note:** macOS (BSD) and Linux (GNU) commands may support different options.

## 2 Practical Exercise
```bash
ls
ls -l
ls -a
ls -lah


# Environment Variables

Environment variables store information used by the shell and programs.

## Common Variables

| Variable | Purpose |
|---|---|
| `$HOME` | Home directory |
| `$USER` | Current username |
| `$SHELL` | Current shell |
| `$PATH` | Directories searched for commands |

## Useful Commands

```bash
echo $HOME
echo $USER
echo $SHELL
echo $PATH
echo $PATH | tr ':' '\n'


# 3 Command Line Basics

## 1. Command History
| Command | Purpose |
|---|---|
| `history` | Show command history |
| `history 10` | Show last 10 entries |
| `history \| grep git` | Search history |
| `Ctrl + R` | Search previous commands |
| `↑ / ↓` | Navigate command history |
| `Tab` | Autocomplete |

## 2. Manual Pages
| Command | Purpose |
|---|---|
| `man ls` | Open command manual |
| `whatis ls` | Short command description |
| `apropos copy` | Search manuals by topic |

Useful keys: `Space` (next page), `b` (previous page), `q` (quit).

## 3. File and Directory Commands

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls -lah` | List files and details |
| `mkdir -p` | Create nested directories |
| `touch` | Create empty files |
| `cp` | Copy files |
| `cp -R` | Copy directories |
| `mv` | Move or rename files |
| `cat` | Display file contents |
| `less` | Read files page by page |
| `head` / `tail` | Show first / last lines |
| `wc -l` | Count lines |
| `file` | Identify file type |
| `rm -i` | Delete with confirmation |
| `rmdir` | Remove empty directory |
| `open .` | Open current directory in Finder |

**Warning:** Avoid `rm -rf` while learning.

## 4. Command Structure

```bash
command [options] [arguments]
```

Example:
```bash
ls -lah ~/Documents
```

- `ls` = Command
- `-lah` = Options
- `~/Documents` = Argument

## 5. Practical Lab

Practise:
- Creating directories and files.
- Copying and moving files.
- Reading and inspecting contents.
- Using command history.
- Exploring manual pages.

**DevOps Relevance:** These commands are essential for managing project files, configuration files, scripts and server logs.
