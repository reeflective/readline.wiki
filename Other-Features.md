
This page contains other features and API functions not documented elsewhere

# Table of Contents

- [Table of Contents](#table-of-contents)
    - [Syntax highlighting](#syntax-highlighting)
    - [Syntax completion](#syntax-completion)

## Syntax highlighting
The shell allows to bind a syntax highlighting function:
```go
SyntaxHighlighter func(line []rune) string
```

The returned line can comprise any combination and setup of escaped color/text effects
applied to the input line: the shell will also adapt when applying its visual selection
highlighting to it.


## Syntax completion
The syntax completion function is different to the `Completer` signature:
```go
SyntaxCompleter func(line []rune, cursor int) (tokens []rune, pos int)
```
As its documentation says, the function should return a list of completion candidates that
are only made of one rune, and the new cursor position (which should generally not change)

Note that the shell already supports automatic insertion of matching quotes and brackets
by default. Therefore this function should be seldom used, and might even disappear in 
a future release.
