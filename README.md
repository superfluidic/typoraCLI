# Typora CLI

A simple command-line launcher for Typora on macOS, similar to BBEdit's `bbedit` command.

## Features

- Open single or multiple files in Typora
- Open directories in Typora
- Auto-create files if they don't exist
- Auto-create parent directories as needed

## Installation

1. Make the script accessible from anywhere by adding it to your PATH:

   ```bash
   # Option 1: Symlink to /usr/local/bin (recommended)
   sudo ln -s "$(pwd)/typora" /usr/local/bin/typora

   # Option 2: Copy to /usr/local/bin
   sudo cp typora /usr/local/bin/typora

   # Option 3: Add this directory to your PATH (add to ~/.zshrc or ~/.bash_profile)
   export PATH="$PATH:/Users/egan/Desktop/_projects_agua/-Repos/typoraCLI"
   ```

2. Verify installation:
   ```bash
   which typora
   typora --help
   ```

## Usage

```bash
# Open a single file
typora document.md

# Open multiple files
typora notes.md todo.md ideas.md

# Create and open a new file
typora new-document.md

# Create nested file (auto-creates directories)
typora docs/project/notes.md

# Open a directory
typora ~/Documents/Notes
```

## Requirements

- macOS
- Typora installed at `/Applications/Typora.app`

## How It Works

The script uses macOS's `open` command to launch Typora with the specified files or directories. If a file doesn't exist, it creates it (along with any necessary parent directories) before opening.
