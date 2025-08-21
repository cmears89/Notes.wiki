# Terminator Cheat Sheet

Terminator is a powerful terminal emulator for Linux that allows you to manage multiple terminals in one window with advanced splitting and grouping features.

## Basic Usage

```bash
terminator         # Start Terminator
terminator -l <layout>    # Start with a saved layout
terminator -p <profile>   # Start with a specific profile
```

## Splitting Terminals

| Action                     | Shortcut           |
|----------------------------|--------------------|
| Split vertically           | Ctrl+Shift+E       |
| Split horizontally         | Ctrl+Shift+O       |

## Navigating Panes

| Action                     | Shortcut           |
|----------------------------|--------------------|
| Move to next terminal      | Ctrl+Tab           |
| Move to previous terminal  | Ctrl+Shift+Tab     |
| Focus on direction (arrow) | Alt+Arrow Key      |

## Managing Terminals

| Action                     | Shortcut           |
|----------------------------|--------------------|
| Close current pane         | Ctrl+Shift+W       |
| Open new tab               | Ctrl+Shift+T       |
| Move between tabs          | Ctrl+PageUp/PageDown |
| Rename tab                 | Right-click tab → Rename |
| Maximize/restore pane      | Ctrl+Shift+X       |

## Copy & Paste

| Action                     | Shortcut           |
|----------------------------|--------------------|
| Copy highlighted text      | Ctrl+Shift+C       |
| Paste                      | Ctrl+Shift+V       |

## Broadcasting Input

| Action                     | Shortcut           |
|----------------------------|--------------------|
| Broadcast to all panes     | Right-click → Broadcast All |
| Broadcast to group         | Right-click → Broadcast Group |

## Layouts & Profiles

- Save custom layouts:  
  **Right-click → Preferences → Layouts**
- Create/Edit profiles:  
  **Right-click → Preferences → Profiles**

## Miscellaneous

| Action                     | Shortcut           |
|----------------------------|--------------------|
| Preferences/settings       | Right-click → Preferences |
| Search in terminal         | Ctrl+Shift+F       |
| Zoom in/out                | Ctrl+Plus, Ctrl+Minus |
| Reset terminal             | Ctrl+Shift+R       |

---

## Resources

- [Terminator GitHub](https://github.com/gnome-terminator/terminator)
- [Terminator Documentation](https://terminator-gtk3.readthedocs.io/en/latest/index.html)