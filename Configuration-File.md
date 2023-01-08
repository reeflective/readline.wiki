
The `.inputrc` file is well established and known from bash users. For those unfamiliar,
the inputrc is a user-wide configuration for specifying input keys behavior for legacy
readline libraries.

The readline library offers a similar file, called `readline.yml`. Its encoding (YAML) 
might be enlarged in the future. The readline shell supports configuration hot-reload.

By default, any application compiled with readline will embed the [default configuration](https://github.com/reeflective/readline/tree/master/readline.yml).
It is advised, however, to directly copy this file into either:
- `~/.config/reeflective/readline.yml`
- `~/.readline.yml`

This is because:
- The YAML library used will not preserve comments when saving the file from a call
  to the readline code, thus impairing users from having explanations about each setting.
- The readline shell will live reload the configuration each time the latter changes
  (also displaying a notification -optionally with the error if loading failed- in the shell)


## Configuration areas
The configuration allows you to configure grossly these overall areas:
- Cursor styles for the various keymap input modes (Vim modes, and Emacs)
- Keybinds for each available keymap (see [here](./Keymaps-&-Widgets) for a list of keymaps and widgets)
- Completion behavior.
- Some elements of prompt behavior.
- History behavior and autosuggestions.


## Keybinds notation

 The configuration file supports different notations for the keys:
* Caret notation (`^C`, `^X^X` `^[A`, ...)
* Hex notation (as the shell reads the keys, eg. `"\e"`, or `'\x01'`)
* Regular expressions, ONLY IF they are enclosed in square brackets or parenthesis.
    Example: `"[!-~]"` is a range matching any non-empty, non-modified character.
             `"(\x1b[0-9])"` matches all numbers entered with Alt modifier (eg. Alt+3)


## Loading configurations

In general, library developers will want to check for a system/user-wide configuration file:
```go
config := app.Shell().Config()

err := config.LoadSystem()

if err != nil && err == readline.ErrNoSystemConfig {
    // Try to load it from somewhere else ?
    // (will append `.readline.yml` to the path if it's a directory)
    config.Load("path/to/file") 
}

// Alternative, this method is useful if you want to load accross the network.
data, err := GetConfigFromNetworkHandler() 
err = config.LoadFromBytes(data)
```

As noted above, any file loaded from one the filesystem-based calls will also be watched
for changes, and automatically reloaded when changed, notifying the user from within the
the shell, optionally with the error message if loading failed.
This is useful as YAML can be quite pesky at times.


## Modifying configuration in code

The readline library also allows library developers to access and modify the configuration
in their code, with an example of a few settings being done here:
```go
config := app.Shell().Config()

// Editing modes
config.InputMode = readline.Vim                       // Because why not.
config.Vim.InsertCursor = readline.CursorBlinkingBeam // Change cursors

// User interface
config.PromptTransient = true    // Regardless of the prompt's content.
config.AutoComplete = true       // Asynchronous, as-you-type autocompletion.
config.HistoryAutosuggest = true // Fish-style history autosuggestions.
```

## Saving configuration

Note that this will actually not preserve the comments in the configuration file.
As well, there might be probably very few occasions on which you want to save the 
configuration file, except from the library is ran for the first time on a system.
In this case, the following call will save the default configuration (with comments):
```go
config := shell.Config()

// If we don't find the configuration in any of the default locations.
err := config.LoadSystem()
if err != nil && err == readline.ErrNoSystemConfig {
    // Passing an empty path will default to ~/.config/reeflective/readline.yml.
    config.SaveDefault("")   
}
```

Otherwise, if you really need, the shell configuration has methods for saving/exporting itself: 
```go
config := shell.Config()

config.SaveSystem()             // Will save to ~/.config/reeflective/readline.yml or ~/.readline.yml
config.Save("/path/to/config") // Will append `.readline.yml` to the path if its a directory.

configBytes, err := config.Export() // Useful for saving accross the network.

```
