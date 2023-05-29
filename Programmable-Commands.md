
### Introduction

Underneath, readline programs and libraries are one of their kind.
They face several challenges that many other pieces of software don't:
- They must handle a plethora of details and tell absolutely everything
  the program and system should do, for everything.
- They make heavy use of arrays and indexing, since the input buffer is
  an array by essence. Therefore, the shell must be very cautious about
  indexing errors.
- Unlike many other programs, even the smallest mistake can make the whole
  session entirely unusable.

For all these reasons, programming readline libraries or extending them is
quite a risky endeavour, and even more in legacy libraries written in C.
And while Go helps having an easier codebase and programming practices, it 
cannot safeguard programmers from various mistakes, such as wrong indexing.

Accordingly, this `readline` library goes a step further so as to provide bold programmers 
the means to safely (and to some extent, easily) extend the shell's functionality, by 
encapsulating the various shell components and offering various methods to manipulate them.
This goes for things like the input line, the cursor, the selections, history sources, macro
and display engines, the completion engine, the register buffers, keymaps and commands.

This page thus explains how to access those components and use them to extend the shell.
For developers who would want to develop such extensions, it also highly advised to go through
the codebase: the latter and its components are heavily commented, so as to facilitate using them.

### Accessing readline components

Below are a few examples of the various readline components and some of the methods
they might offer. We start with the core things: the line, cursor and selection.
Several things should be noted:
- The line offers methods to set, modify and access itself safely. This is so that
  there is no risk of using invalid index positions when doing so.
- The same applies to the cursor: moving it through methods ensures that it can NEVER
  be in an invalid position (negative, or longer than the line buffer).

```go
// Since in some special modes, such as incremental-search, the shell uses a minibuffer,
// the input line and cursor of interest may vary, accessing those can only be done by
// asking the shell to return the relevant line/cursor/selection in the current context:
line, cursor, sel := shell.Line(), shell.Cursor(), shell.Selection()

line.Set([]rune("an input line"))     // Set the input line buffer.
line.Cut(0, 10)                       // Delete the first 10 characters in the line.
line.Insert(100, []rune("foo")...)    // Insert `foo` at the index 100 of the line, if possible.

cursor.Set(line.Len())       // Put the cursor in append mode.
cursor.InsertAt('b')         // Insert a character at the current cursor position.
cursor.Move(-100)            // Move the cursor backward by 100 (or as much of it as possible).
cursor.LineMove(-1)          // Move up a line if the input buffer is a multiline one.
cursor.Char()                // Return the character under cursor, if any.
```

We continue with some other core components:
```go
// Buffers (eg. Vim registers)
buf := shell.Buffers()

buf.SetActive('b') // Set the active register to 'b'
buf.Active()       // The currently selected register (user just typed "<key>)
buf.Get('c')       // Get the contents of register 'c', if any.

buf.Write([]rune("hello world")...)        // Set the contents of the active register
buf.WriteTo('c', []rune("hello world")...) // Set the contents of register 'c'
buf.Reset()                                // Reset the active register (do not clear it, but unselect it)


// History sources
hist := rl.History

// Line buffer state
hist.Undo() // Undo the last line change/insertion.
hist.Redo() // Redo the last line undo change, if any.
hist.Save() // Save the current state of the line in the undo history.

// Previous command lines
hist.Walk(-1)     // Walk to the previous history entry.
hist.Walk(+1)     // Walk to the next history entry.
hist.Write(false) // Write the current line to the history.
```

Finally, we show a few things about some display-related helpers:
```go
// Hint section, allowing to display usage indications.
```

### The keymap engine

Adding command functions to the shell can only be done with the following code:
```go
shell := readline.NewShell()

// The keymap object stores all available keymaps, the currently active ones,
// as well as all the registered command functions. It also provides methods
// to dispatch keys against binds, run pending commands, and some other stuff.
// Most of this is quite advanced and will probably not be of any use to you.
keymap := shell.Keymap

// Commands is map of "command-name":func(), storing all commands.
// The builtin commands func() are all methods of the *Shell type.
// Example: "vi-movement-mode": func (rl *Shell) vimMovementMode() {...}
//          "down-history":     func (rl *Shell) downHistory() {...}
commands := keymap.Commands()

// The most simple (and useless) example of adding a command would be this:
keymap.Commands()["custom-command"] = func() {}
```


### Example
