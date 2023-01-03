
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


## Custom history sources

You can also write a custom history and bind it if it satisfies this interface:

```go
type History interface {
	// Append takes the line and returns an updated number of lines or an error
	Write(string) (int, error)

	// GetLine takes the historic line number and returns the line or an error
	GetLine(int) (string, error)

	// Len returns the number of history lines
	Len() int

	// Dump returns everything in readline. The return is an interface{} because
	// not all LineHistory implementations will want to structure the history in
	// the same way. And since Dump() is not actually used by the readline API
	// internally, this methods return can be structured in whichever way is most
	// convenient for your own applications (or even just create an empty
	//function which returns `nil` if you don't require Dump() either)
	Dump() interface{}
}
```

The following code shows how to write a history satisfying the `History` interface, 
sending history to a gRPC server:

```go
// ClientHistory - Writes and queries only the Client's history
type ClientHistory struct {
	LinesSinceStart int // Keeps count of line since session
	items           []string
}

// Write - Sends the last command to the server for saving
func (h *ClientHistory) Write(s string) (int, error) {

	res, err := transport.RPC.AddToHistory(context.Background(),
		&clientpb.AddCmdHistoryRequest{Line: s})
	if err != nil {
		return 0, err
	}

	// The server sent us back the whole user history,
	// so we give it to the user history (the latter never
	// actually uses its Write() method.
	UserHist.cache = res.Lines

	h.items = append(h.items, s)
	return len(h.items), nil
}

// GetLine returns a line from history
func (h *ClientHistory) GetLine(i int) (string, error) {
	if len(h.items) == 0 {
		return "", nil
	}
	return h.items[i], nil
}

// Len returns the number of lines in history
func (h *ClientHistory) Len() int {
	return len(h.items)
}

// Dump returns the entire history
func (h *ClientHistory) Dump() interface{} {
	return h.items
}
```
