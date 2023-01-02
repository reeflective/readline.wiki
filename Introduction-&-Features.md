
## Current shell libraries

There are several readline libraries available out there, some of them widely used 
and having passed the test of time, which is currently not the case of this one.
However, most of those libraries are somewhat restrained in their feature set, and
lack some of the features that are now commonly found in modern shells.

Some might lack an advanced completion system, hint/UI interfaces, cross-platform
powerful prompt support, or even might have taken architectural decisions preventing
them to fully and correctly implement Emacs/Vim editing modes.

Additionally, none of these libraries make use of a configuration file to let users
use their prefered bindings (be it for editing or completion/search behavior) or
other specific preferences that are quite personal to each one.


## Aims and choices of this package

### Architecture & inspirations
This readline aims to solve most of this, providing a shell that offers a powerful
and architecturally proven keymap, widget-based model, along with a modern user interface
with support for various prompt systems, an advanced completion system and history sources.

The shell from which readline draws its architectural choices, keymap model, and UI features
is the [Z-Shell](https://zsh.sourceforge.io/Doc/Release/The-Z-Shell-Manual.html#The-Z-Shell-Manual). While shell usage is also a personal choice, ZSH offers quite an advanced 
(maybe too much) UI and editing model. Its architecture is, in any case, forethought.

### Simpler APIs, same user experience
Where ZSH would go too far as far as most users are concerned with, this readline library
offers simplified APIs, while preserving the same versatility and user experience whenever
and wherever possible.

A good example of this is the completion system: the ZSH completion engine is just wizardry,
and no one sane would ever think of checking how deep and evolved it is. However, its a very
powerful completion engine, including in its almost default setup.

Additionally, people should spend the least amount of time writing stuff related 
to completion in any way. Not even speaking of those braves who don't care at all.

The readline library offers a quite small but very powerful API for providing completions
to the shell. This API is outright copied after the [carapace library API](https://rsteube.github.io/carapace/carapace.html). Its internals 
are, however, mostly modeled after ZSH completion principles. The net result is a very
powerful completion user experience, with a very simple API to feed it with.
The [console application library](https://github.com/reeflective/console) leverages this (hopefully) for the best.


