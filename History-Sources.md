
Each newly created readline instance will use a `MemoryHistory` history source, which
does not save accepted lines any where, and is wiped when the application exits.

Additionally, the instance supports an arbitrary number of different history sources
to be bound and used: see below for the list of widgets available for this.

A list of history-related widgets and their descriptions is also available [here](./Keymaps-&-Widgets#History-Control).

## File-based command history

The readline library offers a method to create a history source from a file, shown below.
We use this created history just after.
```go
history, err := readline.NewHistoryFromFile("/path/to/.app_history")
```

## Adding and removing histories

We can altogether replace the current in-memory history by simply calling this.
The name of the history is used in the completions and incremental search hints.
```go
shell.AddHistorySource("app history", history)
```

You can also one or more sources by name. If the call is made without names,
all history sources are removed.
```go
    shell.DeleteHistorySource()                                     // Delete all sources
    shell.DeleteHistorySource("local history", "another history")   // Or some of them
```

(By default, readline allows you to cycle through history sources when completing/searching
with `CtrlR` (backward) / `CtrlX` (forward) in Emacs mode, or `CtrlR` (backward) in Vim mode.)

