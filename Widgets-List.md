
### Keymaps

### Widgets

The notation is as follows:
- `widget-name` `(Emacs default key)` `(Vim Normal key)` `(Vim Insert key)`
    Description

## Movement	  	

- `vi-backward-blank-word` `(unbound)` `(B)` `(unbound)`
    Move backward one word, where a word is defined as a series of non-blank characters.

- `vi-backward-blank-word-end` `(unbound)` `(gE)` `(unbound)`
    Move to the end of the previous word, where a word is defined as a series of non-blank characters.

- `backward-char` `(^B ESC-[D)` `(unbound)` `(unbound)`
    Move backward one character.

- `vi-backward-char` `(unbound)` `(^H h ^?)` (`ESC-[D)`
    Move backward one character, without changing lines.

- `backward-word` `(ESC-B ESC-b)` `(unbound)` `(unbound)`
    Move to the beginning of the previous word.

- `vi-backward-word` `(unbound)` `(b)` `(unbound)`
    Move to the beginning of the previous word, vi-style.

- `vi-backward-word-end` `(unbound)` `(ge)` `(unbound)`
    Move to the end of the previous word, vi-style.

- `beginning-of-line` `(^A)` `(unbound)` `(unbound)`
    Move to the beginning of the line. If already at the beginning of the line, move to the beginning of the previous line, if any.

- `vi-beginning-of-line`
    Move to the beginning of the line, without changing lines.

- `down-line` `(unbound)` `(unbound)` `(unbound)`
    Move down a line in the buffer.

- `end-of-line` `(^E)` `(unbound)` `(unbound)`
    Move to the end of the line. If already at the end of the line, move to the end of the next line, if any.

- `vi-end-of-line` `(unbound)` `($)` (`unbound)`
    Move to the end of the line. If an argument is given to this command, 
    the cursor will be moved to the end of the line (argument - 1) lines down.

- `vi-forward-blank-word` `(unbound)` `(W)` `(unbound)`
    Move forward one word, where a word is defined as a series of non-blank characters.

- `vi-forward-blank-word-end` `(unbound)` `(E)` `(unbound)`
    Move to the end of the current word, or, if at the end of the current word, to the end 
    of the next word, where a word is defined as a series of non-blank characters.

- `forward-char` `(^F ESC-[C)` `(unbound)` `(unbound)`
    Move forward one character.

- `vi-forward-char` `(unbound)` `(space l)` `(ESC-[C)`
    Move forward one character.

- `vi-find-next-char` `(^X^F)` `(f)` `(unbound)`
    Read a character from the keyboard, and move to the next occurrence of it in the line.

- `vi-find-next-char-skip` `(unbound)` `(t)` `(unbound)`
    Read a character from the keyboard, and move to the position just before the next occurrence of it in the line.

- `vi-find-prev-char` `(unbound)` `(F)` `(unbound)`
    Read a character from the keyboard, and move to the previous occurrence of it in the line.

- `vi-find-prev-char-skip` `(unbound)` `(T)` `(unbound)`
    Read a character from the keyboard, and move to the position just after the previous occurrence of it in the line.

- `vi-first-non-blank` `(unbound)` `(^)` (`unbound)`
    Move to the first non-blank character in the line.

- `vi-forward-word` `(unbound)` `(w)` `(unbound)`
    Move forward one word, vi-style.

- `forward-word` `(ESC-F ESC-f)` `(unbound)` `(unbound)`
    Move to the beginning of the next word. The editor’s idea of a word is specified with the WORDCHARS parameter.

- `vi-forward-word-end` `(unbound)` `(e)` `(unbound)`
    Move to the end of the next word.

- `vi-goto-column` `(ESC-|)` `(|)` `(unbound)`
    Move to the column specified by the numeric argument.

- `vi-goto-mark` `(unbound)` `(‘)` (`unbound)`
    Move to the specified mark.

- `vi-goto-mark-line` `(unbound)` `(’)` (`unbound)`
    Move to beginning of the line containing the specified mark.

- `up-line` `(unbound)` `(unbound)` `(unbound)`
    Move up a line in the buffer.


## History Control	  	

- `beginning-of-buffer-or-history` `(ESC-<)` (`gg)` `(unbound)`
    Move to the beginning of the buffer, or if already there, move to the first event in the history list.

- `beginning-of-line-hist`
    Move to the beginning of the line. If already at the beginning of the buffer, move to the previous history line.

- `beginning-of-history`
    Move to the first event in the history list.

- `down-line-or-history` `(^N ESC-[B)` `(j)` `(ESC-[B)`
    Move down a line in the buffer, or if already at the bottom line, move to the next event in the history list.

- `vi-down-line-or-history` `(unbound)` `(+)` (`unbound)`
    Move down a line in the buffer, or if already at the bottom line, move to the next event in the history list. 
    Then move to the first non-blank character on the line.

- `down-history` `(unbound)` `(^N)` `(unbound)`
    Move to the next event in the history list.

- `history-beginning-search-backward`
    Search backward in the history for a line beginning with the current line up to the cursor. 
    This leaves the cursor in its original position.

- `end-of-buffer-or-history` `(ESC->)` (`unbound)` `(unbound)`
    Move to the end of the buffer, or if already there, move to the last event in the history list.

- `end-of-line-hist`
    Move to the end of the line. If already at the end of the buffer, move to the next history line.

- `end-of-history`
    Move to the last event in the history list. 

- `history-incremental-search-backward` `(^R ^Xr)` `(unbound)` `(unbound)`
    Search backward incrementally for a specified string. The search is case-insensitive if the search string does not have uppercase 
    letters and no numeric argument was given. The string may begin with ‘^’ to anchor the search to the beginning of the line. 
    A restricted set of editing functions is available in the mini-buffer. Keys are looked up in the special isearch keymap, 
    and if not found there in the main keymap (note that by default the isearch keymap is empty). 
    An interrupt signal, as defined by the stty setting, will stop the search and go back to the original line. 

    Valid iearch widgets:
    * accept-and-hold
    * accept-and-infer-next-history
    * accept-line
    * accept-line-and-down-history
    * backward-delete-char
    * vi-backward-delete-char
    * accept-search
    * backward-delete-word
    * backward-kill-word
    * vi-backward-kill-word
    * clear-screen
    * history-incremental-search-backward
    * history-incremental-search-forward
    * vi-cmd-mode

- `history-incremental-search-forward` `(^S ^Xs)` `(unbound)` `(unbound)`
    Search forward incrementally for a specified string. The search is case-insensitive if the search string does not have uppercase 
    letters and no numeric argument was given. The string may begin with ‘^’ to anchor the search to the beginning of the line. 
    The functions available in the mini-buffer are the same as for history-incremental-search-backward.

- `history-search-forward` `(ESC-N ESC-n)` `(unbound)` `(unbound)`
    Search forward in the history for a line beginning with the first word in the buffer.
    If called from a function by the zle command with arguments, the first argument is taken 
    as the string for which to search, rather than the first word in the buffer.

- `infer-next-history` `(^X^N)` `(unbound)` `(unbound)`
    Search in the history list for a line matching the current one and fetch the event following it.

- `up-line-or-history` `(^P ESC-[A)` `(k)` `(ESC-[A)`
    Move up a line in the buffer, or if already at the top line, move to the previous event in the history list.

- `vi-up-line-or-history` `(unbound)` `(-)` `(unbound)`
    Move up a line in the buffer, or if already at the top line, move to the previous event in the history list. 
    Then move to the first non-blank character on the line.

- `up-line-or-search`
    Move up a line in the buffer, or if already at the top line, search backward in the history for a line 
    beginning with the first word in the buffer. If called from a function by the zle command with arguments, 
    the first argument is taken as the string for which to search, rather than the first word in the buffer.

- `up-history` `(unbound)` `(^P)` `(unbound)`
    Move to the previous event in the history list.

- `history-beginning-search-forward`
    Search forward in the history for a line beginning with the current line up to the cursor. 
    This leaves the cursor in its original position.


## Modifying Text	  	

- `vi-add-eol` `(unbound)` `(A)` `(unbound)`
    Move to the end of the line and enter insert mode.

- `vi-add-next` `(unbound)` `(a)` `(unbound)`
    Enter insert mode after the current cursor position, without changing lines.

- `backward-delete-char` `(^H ^?)` (`unbound)` `(unbound)`
    Delete the character behind the cursor.

- `vi-backward-delete-char` `(unbound)` `(X)` `(^H)`
    Delete the character behind the cursor, without changing lines. 

- `backward-delete-word`
    Delete the word behind the cursor.

- `backward-kill-line`
    Kill from the beginning of the line to the cursor position.

- `backward-kill-word` `(^W ESC-^H ESC-^?)` (`unbound)` `(unbound)`
    Kill the word behind the cursor.

- `vi-backward-kill-word` `(unbound)` `(unbound)` `(^W)`
    Kill the word behind the cursor, without going past the point where insert mode was last entered.

- `capitalize-word` `(ESC-C ESC-c)` `(unbound)` `(unbound)`
    Capitalize the current word and move past it.

- `vi-change` `(unbound)` `(c)` `(unbound)`
    Read a movement command from the keyboard, and kill from the cursor position to the endpoint of the movement. 
    Then enter insert mode. If the command is vi-change, change the current line.

- `vi-change-eol` `(unbound)` `(C)` `(unbound)`
    Kill to the end of the line and enter insert mode.

- `vi-change-whole-line` `(unbound)` `(S)` `(unbound)`
    Kill the current line and enter insert mode.

- `copy-region-as-kill` `(ESC-W ESC-w)` `(unbound)` `(unbound)`
    Copy the area from the cursor to the mark to the kill buffer.

- `copy-prev-word` `(ESC-^_)` `(unbound)` `(unbound)`
    Duplicate the word to the left of the cursor.

- `copy-prev-shell-word`
    Like copy-prev-word, but the word is found by using shell parsing, whereas copy-prev-word looks for blanks. 
    This makes a difference when the word is quoted and contains spaces.

- `vi-delete` `(unbound)` `(d)` `(unbound)`
    Read a movement command from the keyboard, and kill from the cursor position to the endpoint of the movement. 
    If the command is vi-delete, kill the current line.

- `delete-char`
    Delete the character under the cursor.

- `vi-delete-char` `(unbound)` `(x)` `(unbound)`
    Delete the character under the cursor, without going past the end of the line.

- `delete-word`
    Delete the current word.

- `down-case-word` `(ESC-L ESC-l)` `(unbound)` `(unbound)`
    Convert the current word to all lowercase and move past it.

- `vi-down-case` `(unbound)` `(gu)` `(unbound)`
    Read a movement command from the keyboard, and convert all characters from the cursor position to the endpoint of 
    the movement to lowercase. If the movement command is vi-down-case, swap the case of all characters on the current line.

- `kill-word` `(ESC-D ESC-d)` `(unbound)` `(unbound)`
    Kill the current word.

- `vi-insert` `(unbound)` `(i)` `(unbound)`
    Enter insert mode.

- `vi-insert-bol` `(unbound)` `(I)` `(unbound)`
    Move to the first non-blank character on the line and enter insert mode.

- `kill-line` `(^K)` `(unbound)` `(unbound)`
    Kill from the cursor to the end of the line. If already on the end of the line, kill the newline character.

- `vi-kill-line` `(unbound)` `(unbound)` `(^U)`
    Kill from the cursor back to wherever insert mode was last entered.

- `vi-kill-eol` `(unbound)` `(D)` `(unbound)`
    Kill from the cursor to the end of the line.

- `kill-region`
    Kill from the cursor to the mark.

- `kill-buffer` `(^X^K)` `(unbound)` `(unbound)`
    Kill the entire buffer.

- `kill-whole-line` `(^U)` `(unbound)` `(unbound)`
    Kill the current line.

- `vi-match-bracket` `(^X^B)` `(%)` (`unbound)`
    Move to the bracket character (one of {}, () or []) that matches the one under the cursor. If the cursor is not on a bracket character, 
    move forward without going past the end of the line to find one, and then go to the matching bracket.

- `vi-oper-swap-case` `(unbound)` `(g~)` (`unbound)`
    Read a movement command from the keyboard, and swap the case of all characters from the cursor position to the endpoint of the movement. 
    If the movement command is vi-oper-swap-case, swap the case of all characters on the current line.

- `overwrite-mode` `(^X^O)` `(unbound)` `(unbound)`
    Toggle between overwrite mode and insert mode.

- `vi-put-before` `(unbound)` `(P)` `(unbound)`
    Insert the contents of the kill buffer before the cursor.

- `vi-put-after` `(unbound)` `(p)` `(unbound)`
    Insert the contents of the kill buffer after the cursor.

- `quote-line` `(ESC-’)` (`unbound)` `(unbound)`
    Quote the current line; that is, put a ‘’’ character at the beginning and the end, and convert all ‘’’ characters to ‘’\’’’.

- `quote-region` `(ESC-")` (`unbound)` `(unbound)`
    Quote the region from the cursor to the mark.

- `vi-replace` `(unbound)` `(R)` `(unbound)`
    Enter overwrite mode.

- `vi-replace-chars` `(unbound)` `(r)` `(unbound)`
    Replace the character under the cursor with a character read from the keyboard.

- `self-insert` `(printable characters)` `(unbound)` `(printable characters and some control characters)`
    Insert a character into the buffer at the cursor position.

- `vi-substitute` `(unbound)` `(s)` `(unbound)`
    Substitute the next character(s).

- `vi-swap-case` `(unbound)` `(~)` (`unbound)`
    Swap the case of the character under the cursor and move past it.

- `transpose-chars` `(^T)` `(unbound)` `(unbound)`
    Exchange the two characters to the left of the cursor if at end of line, 
    else exchange the character under the cursor with the character to the left.

- `transpose-words` `(ESC-T ESC-t)` `(unbound)` `(unbound)`
    Exchange the current word with the one before it.

- `vi-up-case` `(unbound)` `(gU)` `(unbound)`
    Read a movement command from the keyboard, and convert all characters from the cursor position to the endpoint of the movement to lowercase. 
    If the movement command is vi-up-case, swap the case of all characters on the current line.

- `up-case-word` `(ESC-U ESC-u)` `(unbound)` `(unbound)`
    Convert the current word to all caps and move past it.

- `yank` `(^Y)` `(unbound)` `(unbound)`
    Insert the contents of the kill buffer at the cursor position.

- `vi-yank` `(unbound)` `(y)` `(unbound)`
    Read a movement command from the keyboard, and copy the region from the cursor position to the endpoint 
    of the movement into the kill buffer. If the command is vi-yank, copy the current line.

- `vi-yank-whole-line` `(unbound)` `(Y)` `(unbound)`
    Copy the current line into the kill buffer.


## Arguments	  	

## Completion	  	

## Miscellaneous	  	

## Text Objects	  	

