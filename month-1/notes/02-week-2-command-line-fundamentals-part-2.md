
# Week 2 – Command Line Basics

## 1. Command Flags and Options

Flags modify how a command behaves or displays information.

| Command | Purpose |
|---|---|
| `ls` | List files |
| `ls -l` | Detailed listing |
| `ls -a` | Show hidden files |
| `ls -lah` | Detailed listing with hidden files and readable sizes |

**Short vs Long Options:**
- Short: `ls -a`
- Long: `ls --all`

Both show hidden files.

**Note:** macOS (BSD) and Linux (GNU) commands may support different options.

## 2. Environment Variables

Environment variables store information used by the shell and programs.

| Variable | Purpose |
|---|---|
| `$HOME` | Home directory |
| `$USER` | Current username |
| `$SHELL` | Current shell |
| `$PATH` | Directories searched for commands |

**Useful Commands:**
```bash
echo $HOME
echo $USER
echo $SHELL
echo $PATH
echo $PATH | tr ':' '\n'
```

- `echo` displays a variable's value.
- `PATH` tells the shell where to search for executable commands.
- `tr` replaces characters, here displaying each PATH directory on a separate line.

## 3. Command History

The shell stores previously executed commands.

| Command / Shortcut | Purpose |
|---|---|
| `history` | Show command history |
| `history 10` | Show last 10 entries |
| `history \| grep git` | Search command history |
| `Ctrl + R` | Search previous commands |
| `↑ / ↓` | Navigate command history |
| `Tab` | Autocomplete commands and filenames |
| `fc -l -10` | Show last 10 history entries in Zsh |

## 4. Manual Pages

The `man` command displays documentation for commands.

| Command | Purpose |
|---|---|
| `man ls` | Open command manual |
| `whatis ls` | Short command description |
| `apropos copy` | Search manuals by topic |

**Useful keyboard shortcuts:**
- `Space` – Next page
- `b` – Previous page
- `/pattern` – Search
- `n` – Next match
- `q` – Quit

## 5. File and Directory Commands

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls -lah` | List files and details |
| `mkdir` | Create directories |
| `mkdir -p` | Create nested directories |
| `touch` | Create empty files |
| `cp` | Copy files |
| `cp -R` | Copy directories recursively |
| `mv` | Move or rename files |
| `cat` | Display file contents |
| `less` | Read files page by page |
| `head` | Show first lines |
| `tail` | Show last lines |
| `wc -l` | Count lines |
| `file` | Identify file type |
| `rm -i` | Delete with confirmation |
| `rmdir` | Remove empty directories |
| `open .` | Open current directory in Finder |
| `open -e file.txt` | Open file in TextEdit |

**Useful log command:**
```bash
tail -n 20 system.log
```
Displays the last 20 lines of a file.

**Warning:** Avoid `rm -rf` while learning because it can permanently delete directories and their contents.

## 6. Command Structure

A command generally follows this structure:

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

## 7. Week 2 Integrated Practical Lab

### Step 1 – Create directories

```bash
mkdir -p ~/devops-week2-lab/docs
mkdir -p ~/devops-week2-lab/reports
```

### Step 2 – Create files

```bash
touch ~/devops-week2-lab/README.md
touch ~/devops-week2-lab/docs/commands.txt
touch ~/devops-week2-lab/reports/summary.txt
```

### Step 3 – Add content

```bash
open -e ~/devops-week2-lab/README.md
```

```text
# Week 2 DevOps Lab

I practised:
- Command history
- Manual pages
- Directory creation
- File creation
- Copying and moving files
- Reading file contents
```

### Step 4 – Inspect directories

```bash
cd ~/devops-week2-lab
pwd
ls -lah
ls -lah docs
ls -lah reports
```

### Step 5 – Copy and move files

```bash
cp README.md docs/README-copy.md
mv reports/summary.txt reports/week2-summary.txt
```

### Step 6 – Read and inspect files

```bash
cat README.md
head README.md
wc -l README.md
file README.md
```

### Step 7 – Check command history

```bash
history | grep mkdir
history | grep cp
history | grep mv
```

## 8. Practical Lab Results

Complete this section after performing the lab.

- [ ] Created directories.
- [ ] Created files.
- [ ] Added content to README.md.
- [ ] Inspected directory structures.
- [ ] Copied files.
- [ ] Moved/renamed files.
- [ ] Read and inspected file contents.
- [ ] Checked command history.
- [ ] Explored manual pages.

## 9. Problems Encountered

Record errors and how you resolved them.(if any)

- Problem:
- Cause:
- Solution:

## 10. What I Learned

Write 3–5 things in your own words after completing the exercises.
- Command history
- Manual pages
- Directory creation
- File creation
- Copying and moving files
- Reading file contents

## 11. DevOps Relevance

Command-line skills are essential for:

- Managing project files and directories.
- Inspecting configuration files.
- Reading application and system logs.
- Troubleshooting Linux servers.
- Understanding environment variables.
- Automating administrative tasks.

**Key Takeaway:** Learn how to use commands, understand their options, and find documentation using `man`. Practical experience matters more than memorizing every command.
