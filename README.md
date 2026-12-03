# notes-cli-tool

A lightweight command-line note-taking app built with Python and Click, storing notes locally in JSON format.

## Installation

Requires Python 3.10+ and [Poetry](https://python-poetry.org/).

```bash
git clone [https://github.com/saicharan13245-ship-it/notes-cli-tool.git](https://github.com/saicharan13245-ship-it/notes-cli-tool.git)
cd notes-cli-tool
poetry install
```

## Usage

All commands take a target filename first:

```bash
# Create a note
poetry run notes mynotes.txt create "Todo" --content "Buy milk" --tags "home, urgent"

# Read a specific note
poetry run notes mynotes.txt read "Todo"

# Update a note's content and/or tags
poetry run notes mynotes.txt update "Todo" --content "Buy milk and eggs" --tags "home, groceries"

# List all notes (optionally filter by tag or keyword)
poetry run notes mynotes.txt show
poetry run notes mynotes.txt show --tag home
poetry run notes mynotes.txt show --keyword milk

# Delete a note
poetry run notes mynotes.txt delete "Todo"
```
