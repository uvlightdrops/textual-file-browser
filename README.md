# textual-file-browser

Reusable TUI file browser for Textual. Navigate project files with VI-style keybindings, lazy loading, and .gitignore support.

## Features

- **FileTree**: Recursive directory navigation with expand/collapse
- **VI-style navigation**: hjkl keybindings (k/j for up/down, h/l for expand/collapse)
- **Lazy loading**: Efficient for large projects
- **.gitignore-aware**: Configurable ignore patterns
- **File highlighting**: Mark new/important files with icons
- **Callback integration**: Flexible file selection handling
- **File content access**: Read selected file content on demand

## Installation

```bash
pip install git+https://github.com/uvlightdrops/textual-file-browser.git
```

Or locally:
```bash
pip install -e /path/to/textual-file-browser
```

## Quick Start

```python
from textual.app import ComposeResult, Screen
from textual_file_browser import FileTree

class MyApp(Screen):
    def compose(self) -> ComposeResult:
        tree = FileTree(project_root=".", ignore_patterns=[".git", "__pycache__"])
        yield tree
    
    def on_mount(self):
        tree = self.query_one(FileTree)
        tree.set_on_file_selected(self.on_file_selected)
    
    def on_file_selected(self, file_path: str):
        print(f"Selected: {file_path}")
```

## Components

- `FileTree`: Main file browser widget with VI-style navigation
- Full VI keybindings: j/k (up/down), h/l (collapse/expand), e (edit/open)

## Keyboard Shortcuts

- `j` / `k`: Down / Up
- `h` / `l`: Collapse / Expand
- `e`: Open/Edit selected file
- `Enter`: Toggle node
