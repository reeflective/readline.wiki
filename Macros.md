
## Emacs mode

When using emacs editing mode, the default binds for recording/running/printing a macro are:

- "C-X("    `start-kbd-macro`  
- "C-X)"    `end-kbd-macro`  
- "C-XE"    `call-last-kbd-macro`  

Below is an example of recording and running a macro in Emacs mode:

## Vim mode

Two additional macro commands have been implemented in this library, so as to enable
Vim-style macro recording and invocation. The binds are as follows:

**Command mode** 
- "q"  `macro-toggle-record`    
- "@"  `macro-run`    
**Insert mode**  
"M-q"   `macro-toggle-record`    
"M-@"   `macro-run`    

Both commands will read a key from the keyboard, which will be used as 
the letter ID in which to store the macro (before recording), or invoke it.

Below is the same example in Vim-mode:
