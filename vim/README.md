# Vim Shortcuts

## Basic Navigation
- `h, j, k, l` - Move left, down, up, right
- `w` - Move to next word
- `b` - Move to previous word
- `e` - Move to end of word
- `0` - Move to beginning of line
- `$` - Move to end of line
- `gg` - Go to first line
- `G` - Go to last line
- `5G` or `:5` - Go to line 5
- `Ctrl + f` - Page down
- `Ctrl + b` - Page up
- `%` - Jump to matching bracket/parenthesis

## Modes
- `i` - Insert mode (before cursor)
- `a` - Insert mode (after cursor)
- `I` - Insert at beginning of line
- `A` - Insert at end of line
- `o` - Open new line below
- `O` - Open new line above
- `v` - Visual mode (character selection)
- `V` - Visual line mode
- `Ctrl + v` - Visual block mode
- `Esc` - Return to normal mode
- `:` - Command mode

## Editing
- `x` - Delete character under cursor
- `dd` - Delete entire line
- `d5` - Delete 5 lines
- `dw` - Delete word
- `d$` - Delete to end of line
- `d0` - Delete to beginning of line
- `yy` - Copy (yank) line
- `y5` - Copy 5 lines
- `yw` - Copy word
- `p` - Paste after cursor
- `P` - Paste before cursor
- `u` - Undo
- `Ctrl + r` - Redo
- `r` - Replace single character
- `R` - Replace mode
- `s` - Substitute character (delete and insert)
- `S` - Substitute line (delete line and insert)

## Search and Replace
- `/pattern` - Search forward for pattern
- `?pattern` - Search backward for pattern
- `n` - Next search result
- `N` - Previous search result
- `*` - Search for word under cursor (forward)
- `#` - Search for word under cursor (backward)
- `:%s/old/new/g` - Replace all occurrences in file
- `:%s/old/new/gc` - Replace all with confirmation
- `:s/old/new/g` - Replace all in current line

## File Operations
- `:w` - Save file
- `:w filename` - Save as filename
- `:wq` or `:x` - Save and quit
- `:q` - Quit (if no changes)
- `:q!` - Quit without saving
- `:e filename` - Open file
- `:r filename` - Insert file contents
- `:!command` - Execute shell command

## YAML/Kubernetes Specific Tips
- `:set tabstop=2` - Set tab width to 2 spaces
- `:set shiftwidth=2` - Set indent width to 2 spaces
- `:set expandtab` - Use spaces instead of tabs
- `:set autoindent` - Auto-indent new lines
- `>>` - Indent line right
- `<<` - Indent line left
- `5>>` - Indent 5 lines right
- `=%` - Auto-indent code block (cursor on opening brace)
- `gg=G` - Auto-indent entire file
- `:set paste` - Paste mode (prevents auto-indent issues)
- `:set nopaste` - Disable paste mode

## Multiple Files/Windows
- `:split filename` or `:sp` - Horizontal split
- `:vsplit filename` or `:vsp` - Vertical split
- `Ctrl + w + h/j/k/l` - Navigate between windows
- `Ctrl + w + w` - Switch to next window
- `:tabnew filename` - Open in new tab
- `gt` - Next tab
- `gT` - Previous tab
- `:tabclose` - Close current tab

## Useful for Configuration Files
- `:set number` - Show line numbers
- `:set nonumber` - Hide line numbers
- `:set syntax=yaml` - Set YAML syntax highlighting
- `:set foldmethod=indent` - Enable folding by indentation
- `za` - Toggle fold at cursor
- `zR` - Open all folds
- `zM` - Close all folds
- `/^apiVersion` - Find Kubernetes API version lines
- `/^kind:` - Find Kubernetes resource kind lines