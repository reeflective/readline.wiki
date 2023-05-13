
In addition to customize the keybinds directly through the configuration file
(which is oriented toward users of the shell readline, rather than library developers),
the shell API allows to add custom `EventCallbacks` which can:
- Modify the current input line and cursor position.
- Specify a widget to be ran after they are called.
- Give a new hint to print below the line, or directives on the display.
- Ask to forward the key that has triggered them down to the next keymap.

The following is a function callback:
```go
var killerCallback = func(key string, line []rune, cursor int) readline.EventReturn {
    ret := readline.EventReturn{}

    // We might modify the line and move the cursor, depending on the key, etc.
    ret.NewPos = cursor - len(line) 
    ...
        
    // In addition -or instead-, we can specify various things to be done after us:
    ret.Widget = "vi-kill-buffer" // Run this widget to remove the line. 
    ret.AcceptLine = true         // Return the line (we could use "accept-line" widget also)
}
```

We can bind this callback handler to a given keymap, with a given keybind:
Note that the keybind parameter (the first) accepts the same [notations](./Configuration-File#Keybinds-notation) as the configuration.
```go
shell.AddEvent("^E", killerCallback, "viins", "vicmd")  // Add it to specific keymaps only
shell.AddEvent("^E", killerCallback)                    // Add it to all keymaps
```

We can also remove a callback like this:
```go
shell.DelEvent("^E", "viins")   // Remove from a specific keymap
shell.DelEvent("^E")            // Remove from all keymaps
```

### Introduction

### Accessing readline components

### Example
