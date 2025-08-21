# tmux Cheat Sheet

## Starting tmux
```bash
tmux           # Start a new tmux session
tmux new -s <name>   # Start a new session with a name
```

## Attaching & Detaching
```bash
tmux attach -t <name>    # Attach to a named session
tmux detach              # Detach (Ctrl-b d)
tmux ls                  # List sessions
tmux kill-session -t <name>    # Kill a session
```

## Prefix Key
- Most commands start with the prefix: **Ctrl-b**  
  (Hold Control, press b, then the following key)

## Window Management
| Action               | Command                |
|----------------------|------------------------|
| New window           | Ctrl-b c               |
| Rename window        | Ctrl-b ,               |
| Switch window        | Ctrl-b n (next)        |
|                      | Ctrl-b p (previous)    |
| List windows         | Ctrl-b w               |
| Close window         | Ctrl-b &               |

## Pane Management
| Action                 | Command                        |
|------------------------|--------------------------------|
| Split horizontally     | Ctrl-b "                       |
| Split vertically       | Ctrl-b %                       |
| Switch pane            | Ctrl-b o                       |
| Move focus             | Ctrl-b arrow key               |
| Resize pane            | Ctrl-b : resize-pane -D/-U/-L/-R <N> |
| Close pane             | Ctrl-b x                       |

## Copy & Paste (tmux copy mode)
| Action                 | Command                |
|------------------------|------------------------|
| Enter copy mode        | Ctrl-b [               |
| Move cursor            | Arrow keys (or vi keys)|
| Start selection        | Space                  |
| Copy selection         | Enter                  |
| Paste                  | Ctrl-b ]               |

## Session Management
| Action                 | Command                        |
|------------------------|--------------------------------|
| New session            | tmux new -s <name>             |
| List sessions          | tmux ls                        |
| Switch session         | Ctrl-b s / tmux attach -t <name>|
| Kill session           | tmux kill-session -t <name>    |

## Miscellaneous
| Action                 | Command                        |
|------------------------|--------------------------------|
| Reload config          | Ctrl-b : source-file ~/.tmux.conf |
| Show shortcuts/help    | Ctrl-b ?                       |
| Synchronize panes      | Ctrl-b : setw synchronize-panes on/off |

---

## Useful tmux commands
```bash
tmux list-keys           # List all key bindings
tmux list-commands       # List all tmux commands
tmux show-options -g     # Show global options
```

## Customization
- Edit `~/.tmux.conf` to add custom key bindings and settings.

---

## Resources
- [tmux man page](https://man7.org/linux/man-pages/man1/tmux.1.html)
- [tmux GitHub](https://github.com/tmux/tmux)