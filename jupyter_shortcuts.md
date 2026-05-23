# Jupyter Notebook Keyboard Shortcuts (Linux)

A productivity-focused cheat sheet for Linux users using Jupyter Notebook (`.ipynb`).

---

## 1. Mode Basics

Jupyter has **two modes**:

- **Command mode (blue border)** → edit notebook structure (cells, cut, paste, etc.)
- **Edit mode (green border)** → edit the content of a cell

| Key       | Mode            | Action                     |
|-----------|----------------|----------------------------|
| Enter     | Command → Edit | Enter edit mode            |
| Esc       | Edit → Command | Enter command mode         |

---

## 2. Cell Operations (Command Mode)

| Shortcut          | Action                        |
|------------------|-------------------------------|
| A                | Insert a new cell **above**   |
| B                | Insert a new cell **below**   |
| X                | Cut selected cell(s)          |
| C                | Copy selected cell(s)         |
| V                | Paste cell(s) **below**       |
| Shift + V        | Paste cell(s) **above**       |
| D, D             | Delete cell (press D twice)   |
| Z                | Undo delete cell              |
| Shift + M        | Merge selected cells          |
| Ctrl + Shift + - | Split cell at cursor          |

---

## 3. Cell Type (Command Mode)

| Shortcut | Action                     |
|----------|----------------------------|
| Y        | Change cell to **Code**     |
| M        | Change cell to **Markdown** |
| R        | Change cell to **Raw**      |
| 1–6      | Change Markdown heading level (# → ######) |

---

## 4. Running Cells

| Shortcut        | Action                                 |
|-----------------|----------------------------------------|
| Shift + Enter   | Run cell and move to **next cell**     |
| Ctrl + Enter    | Run cell and **stay in same cell**     |
| Alt + Enter     | Run cell and **insert new cell below** |

---

## 5. Navigation (Command Mode)

| Shortcut     | Action                  |
|-------------|------------------------|
| Up/Down     | Move **up/down** in cells |
| K / J       | Move **up/down** (vim-style) |
| Ctrl + Shift + - | Split cell at cursor |

---

## 6. Edit Mode Shortcuts

| Shortcut         | Action                               |
|-----------------|--------------------------------------|
| Ctrl + A         | Select all text in the cell          |
| Ctrl + Z         | Undo                                 |
| Ctrl + Shift + Z / Ctrl + Y | Redo                     |
| Ctrl + /         | Comment/uncomment selected lines     |
| Tab              | Code completion / indent             |
| Shift + Tab      | Tooltip / parameter info             |

---

## 7. Kernel and Notebook Operations

| Shortcut      | Action                        |
|---------------|-------------------------------|
| 0, 0          | Restart kernel (press 0 twice)|
| Ctrl + S      | Save notebook                 |
| I, I          | Interrupt kernel (press I twice)|
| Shift + L     | Toggle line numbers            |

---

## 8. Miscellaneous / Useful Tricks

- `H` → Show all keyboard shortcuts (command mode)
- `Ctrl + Shift + P` → Open command palette
- `%timeit` → Time execution of a line (magic command)
- `%%timeit` → Time execution of a whole cell

---

### 💡 Linux-Specific Productivity Tips

1. On Linux, use `Ctrl` instead of `Cmd` (macOS).
2. Use `Shift + Enter` frequently to maintain workflow.
3. `Tab` + `Shift + Tab` is your best friend for exploring functions quickly.
4. Keep a one-page cheat sheet open in your browser for reference until shortcuts become muscle memory.