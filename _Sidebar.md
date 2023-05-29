* [Home](https://github.com/maxlandon/readline/wiki)
----

### Users

<details>
<summary>Options</summary>
<ul>
        <li><a href="./Options#introduction">Introduction</a></li>
        <li><a href="./Options#setting-options-in-the-inputrc-file">Setting options in the <code>.inputrc</code> file</a></li>
        <li><a href="./Options#options">Options</a></li>
    </ul></li>
</ul>
</details>

<details>
<summary>Keymaps & Commands</summary>
<ul>
    <li><a href="#table-of-contents">Table of Contents</a></li>
    <li><a href="#./Keymaps-&-Commands#keymaps">Keymaps</a><ul>
        <li><a href="./Keymaps-&-Commands#available-keymaps">Available keymaps</a></li>
        <li><a href="./Keymaps-&-Commands#key-dispatch--matching">Key dispatch & matching</a></li>
        <li><a href="./Keymaps-&-Commands#example">Example</a></li>
    </ul></li>
    <li><a href="./Keymaps-&-Commands#commands">Commands</a><ul>
        <li><a href="./Keymaps-&-Commands#movement">Movement</a></li>
        <li><a href="./Keymaps-&-Commands#modifying-text">Modifying Text</a></li>
        <li><a href="./Keymaps-&-Commands#arguments">Arguments</a></li>
        <li><a href="./Keymaps-&-Commands#macros">Macros</a></li>
        <li><a href="./Keymaps-&-Commands#history-control">History Control</a></li>
        <li><a href="./Keymaps-&-Commands#completion">Completion</a></li>
        <li><a href="./Keymaps-&-Commands#miscellaneous">Miscellaneous</a></li>
        <li><a href="./Keymaps-&-Commands#text-objects">Text Objects</a></li>
    </ul></li>
</ul>
</details>

<details>
<summary>Default Binds & Options</summary>
<ul>
    <li><a href="./Default-Binds-&-Options#options">Options</a></li>
    <li><a href="./Default-Binds-&-Options#emacs">Emacs</a><ul>
        <li><a href="./Default-Binds-&-Options#emacs-standard">Emacs standard</a></li>
        <li><a href="./Default-Binds-&-Options#emacs-meta">Emacs Meta</a></li>
        <li><a href="./Default-Binds-&-Options#emacs-ctrlx">Emacs CtrlX</a></li>
    </ul></li>
    <li><a href="./Default-Binds-&-Options#vim">Vim</a><ul>
        <li><a href="./Default-Binds-&-Options#insert">Insert</a></li>
        <li><a href="./Default-Binds-&-Options#command">Command</a></li>
        <li><a href="./Default-Binds-&-Options#visual">Visual</a></li>
        <li><a href="./Default-Binds-&-Options#operator-pending">Operator Pending</a></li>
    </ul></li>
    <li><a href="./Default-Binds-&-Options#completion--isearch">Completion & Isearch</a><ul>
        <li><a href="./Default-Binds-&-Options#menu-select">Menu-Select</a></li>
        <li><a href="./Default-Binds-&-Options#incremental-search">Incremental Search</a></li>
        <li><a href="./Default-Binds-&-Options#non-incremental-search">Non-incremental Search</a></li>
    </ul></li></ul></li>
</ul>
</details>

<details>
<summary>Macros</summary>
<ul>
        <li><a href="./Macros#emacs-mode">Emacs mode</a></li>
        <li><a href="./Macros#vim-mode">Vim mode</a></li>
    </ul></li></ul></li>
</ul>
</details>

<details>
<summary>Vim (additional features)</summary>
<ul>
        <li><a href="./Vim-Mode#registers">Registers</a></li>
        <li><a href="./Vim-Mode#text-objects-examples">Text objects (examples)</a></li>
    </ul></li>
</ul>
</details>


----
### Developers 

<details>
<summary>Introduction</summary>
<ul>
        <li><a href="./Introduction#current-shell-libraries">Current shell libraries</a></li>
        <li><a href="./Introduction#original-readline-compatiblity">Original readline compatiblity</a></li>
        <li><a href="./Introduction#aims-and-choices-of-this-package">Aims and choices of this package</a><ul>
            <li><a href="./Introduction#architecture--inspirations">Architecture & inspirations</a></li>
            <li><a href="./Introduction#simpler-apis-same-user-experience">Simpler APIs, same user experience</a></li>
        </ul></li></ul></li>
</ul>
</details>

<details>
<summary>Configuration File</summary>
<ul>
            <li><a href="./Configuration-File#loading-configurations">Loading configurations</a></li>
            <li><a href="./Configuration-File#global-options">Global options</a></li>
            <li><a href="./Configuration-File#key-bindings">Key bindings</a></li>
        </ul></li></ul></li>
</ul>
</details>

<details>
<summary>History Sources</summary>
<ul>
        <li><a href="./History-Sources#file-based-command-history">File-based command history</a></li>
        <li><a href="./History-Sources#adding-and-removing-histories">Adding and removing histories</a></li>
        <li><a href="./History-Sources#custom-history-sources">Custom history sources</a></li>
    </ul></li>
</ul>
</details>

<details>
<summary>Prompts</summary>
<ul>
        <li><a href="./Prompts#prompt-handlers">Prompt handlers</a></li>
        <li><a href="./Prompts#logging-to-the-shell">Logging to the shell</a><ul>
            <li><a href="./Prompts#transient-log">Transient log</a></li>
            <li><a href="./Prompts#classic-prompt-log">Classic prompt log</a></li>
            <li><a href="./Prompts#demo">Demo</a></li>
        </ul></li></ul></li>
</ul>
</details>

<details>
<summary>Programable Commands</summary>
<ul>
        <li><a href="./Programmable-Commands#table-of-contents">Table of Contents</a></li>
        <li><a href="./Programmable-Commands#introduction">Introduction</a></li>
        <li><a href="./Programmable-Commands#accessing-readline-components">Accessing readline components</a></li>
        <li><a href="./Programmable-Commands#the-keymap-engine">The keymap engine</a></li>
        <li><a href="./Programmable-Commands#example-1-adding-a-url-selection-command">Example 1: Adding a URL-selection command</a></li>
        <li><a href="./Programmable-Commands#example-2-adding-a-surround-change-command">Example 2: Adding a surround-change command</a></li>
    </ul></li>
</ul>
</details>

<details>
<summary>Completions & Hints</summary>
<ul>
        <li><a href="./Completions-&-Hints#the-completions-container">The <code>Completions</code> container</a></li>
        <li><a href="./Completions-&-Hints#completion-candidates">Completion Candidates</a></li>
        <li><a href="./Completions-&-Hints#autosuffix-removal">Autosuffix removal</a></li>
        <li><a href="./Completions-&-Hints#hints-and-usage-strings">Hints and usage strings</a></li>
    </ul></li>
</ul>
</details>


<details>
<summary>Syntax Highlighting</summary>
<ul>
        <li><a href="./Syntax-Highlighting#builtin-highlighting">Builtin highlighting</a></li>
        <li><a href="./Syntax-Highlighting#writing-the-callback">Writing the callback</a></li>
    </ul></li>
</ul>
</details>

<details>
<summary>Multiline support</summary>
<ul>
        <li><a href="./Multiline#writing-the-callback">Writing the callback</a></li>
        <li><a href="./Multiline#example">Example</a></li>
    </ul></li>
</ul>
</details>




<!-- * [Home](https://github.com/maxlandon/readline/wiki) -->
<!-- ---- -->
<!-- * [Introduction](./Introduction-&-Features) -->
<!-- * [Configuration file](./Configuration-File) -->
<!-- * [Keymaps & Commands](./Keymaps-&-Commands) -->
<!-- * [Default Binds & Options](./Default-Binds-&-Options) -->
<!-- * [Prompts](./Prompts) -->
<!-- * [History Sources](./History-Sources) -->
<!-- * [Vim mode](./Vim-Mode) -->
<!-- * [Programmable Commands](./Programmable-Commands) -->
<!-- * [Completions & Hints](./Completions-&-Hints) -->
<!-- * [Other features](./Other-Features) -->
<!-- * [Syntax Highlighting](./Syntax-Highlighting) -->
<!-- * [Multiline support](./Multiline) -->
