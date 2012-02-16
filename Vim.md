## Replace text in multiple files
Extracted from `argdo` documentation
```vim
:args *.[ch]
:argdo %s/\\<my_foo\\>/My_Foo/ge | update
```

This changes the word "my_foo" to "My_Foo" in all *.c and *.h files.  The "e"
flag is used for the ":substitute" command to avoid an error for files where
"my_foo" isn't used.  ":update" writes the file only if changes were made.

If error `E21: Cannot make changes, 'modifiable' is off` is fired, you must do:
```vim
:set modifiable
```

## Replace text in multiple files
Append text to end of multiple lines:
```vim
CTRL-v(movement)$A
```

## Useful commands by mode

#### Normal mode
* `zt` Scroll to place current line near top of screen
* `zz` Scroll to place current line near middle of screen
* `zb` Scroll to place current line near bottom of screen
* `I` Move to first-non blank caracter of the line and enter insert mode
* `A` Move to the end of the line and enter insert mode
* `D` Delete from cursor to end of line
* `J` Join lines with space
* `gJ` Join lines without space
* `ciw` or `bcw` Change word under the cursor and enter insert mode
* `[m` / `]m` Search backward/forward for the start of a method
* `[M` / `]M` Search backward/forward for the end of a method
* `,wq` Write buffer and close (without closing the window)
* `q/` or `q:` Opens the command line window with the history of searches or commands
* `CTRL-w u` Merge current tab into previous buffer
* `CTRL-o` Move to the previous position after a jump
* `'.` Go to line of previous edit
* `gi` Go to line of previous edit and enter insert mode
* `"0p` Paste last yank (not delete)
* `zR` Expand all folds (Unfold all)
* `={motion}` Autoindent lines
* `==` Autoindent current line

#### Insert mode

* `CTRL-d` Delete one shift of indent in current line
* `CTRL-t` Insert one shift of indent in current line
* `CTRL-a` Insert previously inserted text (not in current insert mode)
* `0CTRL-d` Delete all indent in current line
* `CTRL-p` Paste last written word
* `CTRL-y` Insert the character above the cursor
* `CTRL-e` Insert the character below the cursor
* `CTRL-o` Accept one command for normal mode and return to insert mode
* `CTRL-w` Delete until start of the word

#### Visual mode
* `CTRL-g` Toggle between select and visual mode (to replace selection with text)
* `gv` Toggle between current and previous selection
* `o` Jump to the other end of a visual selection
* `R` Delete selected lines and enter insert mode
* `u` Make the selected text all lowercase
* `U` Make the selected text all uppercase
* `vir` Select inside block or method
* `var` Select block or method

#### Command mode
* `:e!` Restore original file
* `CTRL-r"` Paste yanked text into command line
* `CTRL-f` Opens the command line window with the history of commands


## Useful commands of plugins

#### EasyMotion
* `,w` Beginning of a word forward
* `,b` Beggining of a word backward
* `,f{char}` Find {char} to the right

#### Cucumber
* `CTRL-]` Jumps to step definition from a cucumber feature

#### Zen Coding
* `CTRL-y,` Expand zen coding rule

#### Slime
Slime is a plugin to send input from Vim to a terminal. There is also a similar alternative called [Vicle](https://github.com/vim-scripts/Vicle).

1. Open a `screen` from a terminal. Type `screen -S session_name` if you want to give specific name to the session.
2. In Vim, press `CTRL-c CTRL-c` to link the buffer to the screen. It will prompt for session name, hit tab if you started an anonymous screen session.
3. Type code in Vim. If you want to enable syntax highlight and it's an unsaved file, fire the command `:set filetype=ruby`. If you hit `CTRL-c CTRL-c`, the code in current paragraph (or current selection) will be sent to the screen session. Open there an _irb_, _pry_, _rails console_ or whatever.