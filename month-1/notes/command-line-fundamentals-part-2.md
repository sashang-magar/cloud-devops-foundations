# Command Flags and Options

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

## Practical Exercise
```bash
ls
ls -l
ls -a
ls -lah