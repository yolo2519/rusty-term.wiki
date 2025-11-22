# Terminal, Shell, PTY, Readline, and TUI Programs — A Conceptual Overview

This document provides a structured explanation of how terminal emulators, shells, PTYs, readline-based programs, and TUI programs interact.  
It summarizes the fundamental concepts needed to understand modern terminal behavior and why programs inside a terminal cannot “see” the actual screen.

---

## 1. Terminals and Programs Are Separate Worlds

A terminal emulator (iTerm2, Alacritty, Kitty, GNOME Terminal, etc.) and a shell program (bash, zsh, fish) are *independent systems*, connected only through a **byte stream**.

```
[Program] → outputs bytes → [Terminal Emulator] → renders screen
[Terminal Emulator] → sends keystrokes → [Program]
```

There is:

- no shared memory  
- no shared screen buffer  
- no shared internal state  
- no bidirectional screen sync  

The terminal is a *renderer*, the shell is a *command interpreter*.

---

## 2. The Shell’s Internal State Is Logical, Not Visual

A shell (bash, zsh, etc.) maintains purely logical state, not visual state:

- environment variables  
- shell-local variables  
- alias/function definitions  
- command parsing/execution state  
- job control  
- history  
- readline input buffer  
- cursor index *inside the input buffer*  
- prompt logic (`PS1`)

The shell does **not** know:

- what is currently drawn on the screen  
- what was drawn before  
- the actual cursor position in terminal coordinates  
- scrollback content  
- whether the user resized the window (except via SIGWINCH)

The shell considers the terminal a **write-only** output device.

---

## 3. The Terminal Emulator Maintains the Visual State

The terminal emulator maintains its own, independent visual model:

- full screen buffer (characters + attributes)  
- scrollback buffer  
- cursor position  
- primary vs alternate screen  
- VT100/ANSI rendering modes  
- window size  
- color, font, pixel layout  
- selection and clipboard  
- tabs/windows (GUI terminals)

The terminal **never exposes** its screen buffer to programs.

Programs cannot query:

- “What is currently on the screen?”  
- “What was displayed 10 lines ago?”  
- “Where is the cursor visually?”  
- “What did the user scroll to?”

No such API exists.

---

## 4. Why Programs Cannot See Past Output

The terminal protocol is fundamentally **one-way**:

```
program → escape sequences → terminal
```

And only user input goes back:

```
terminal → encoded keystrokes → program
```

There is *no* reverse channel for visual information.  
Vim, less, htop, fzf, bash—none of them know what’s currently painted.

This is a legacy of the original hardware terminals (VT100).

---

## 5. Readline Programs vs TUI Programs

### Readline-based programs (bash, gdb prompt, many REPLs):  
- rely on canonical mode  
- rely on terminal echo and line editing  
- track only “logical” input line text  
- redraw only the prompt and input line  
- do *not* control the entire screen  
- do *not* maintain a virtual screen model

They do not know what the screen visually looks like.

---

### TUI (Text-Based UI) programs (vim, htop, fzf, less):  
- enter raw mode  
- disable canonical/echo  
- interpret every keystroke themselves  
- maintain **their own virtual screen model**  
- render the entire UI using VT100 escape sequences  
- use primary/alternate screen buffers  
- redraw by computing screen diffs

Crucially:

> A TUI program maintains its *own imagined screen*,  
> and assumes the terminal will render its commands correctly.  
> It cannot verify the terminal's actual screen content.

If the terminal emulator misbehaves, the screen goes out of sync.

---

## 6. PTYs Provide TTY Semantics

Many programs require a PTY:

- shells (bash, zsh, fish)  
- TUI programs (vim, htop, fzf)  
- programs checking `isatty()`  
- anything requiring cursor movement, raw mode, or color logic

Programs that **do not** need PTY:

- compilers  
- build/test tools  
- scripts  
- most non-interactive CLI tools  
- text-processing commands

Tools like Cursor, VSCode, Claude Code, and Codex decide between:

- **PTY** → for interactive/TUI  
- **pipes/system()** → for automated, non-interactive commands

---

## 7. TUI Programs Can Drift Out of Sync with the Terminal

Because TUI programs render using:

```
virtual_screen --diff--> VT100 sequences --→ terminal
```

They assume:

- correct cursor movement  
- correct erase behavior  
- correct scroll region behavior  
- correct alternate screen handling  
- correct character/attribute rendering

If the terminal emulator has a bug or behaves differently:

- cursor jumps unexpectedly  
- stale characters remain  
- color attributes leak  
- layouts corrupt  
- redraw glitches appear  
- nested terminals amplify issues (ssh → tmux → vim)

This is normal and expected.

---

## 8. Programs Cannot Know What Was Displayed Before

No program can ask:

- “What is on line 3 of the screen?”  
- “What was printed last?”  
- “What is in the scrollback?”  
- “What is the current screen layout?”  

Programs simply don’t have access to this information.

Even vim cannot inspect the terminal to see how the terminal rendered previous escape sequences.

The model is intentionally one-directional.

---

## 9. Summary

**Shells maintain semantic/logical state.  
Terminals maintain visual state.  
Readline programs edit input lines.  
TUI programs maintain a private virtual screen and trust the terminal to draw it.  
No program can read the terminal’s actual screen or past display.**

Understanding this separation is key to building:

- terminal emulators  
- PTY systems  
- AI shell agents  
- TUI editors  
- terminal multiplexers  
