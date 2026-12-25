<link rel="stylesheet" type="text/css" href="https://fonts.googleapis.com/css?family=Ubuntu:regular,bold&subset=Latin">
<style>
	* {
		font-family: Ubuntu, "times new roman", times, roman, serif;
	}
	img[alt='icon'] { width: 64px; height: 64px; }
	img[alt='app'] { min-height: 300px; }
	img[alt='giphy'] {
		max-height: 210px;
		display: inline-block;
		margin-right: 16px;
		border: 1px solid #c4c4c4;
	}
	img[alt='dialog'] {
		max-height: 200px;
	}
	img[alt='frame'] {
		max-height: 360px;
	}
	img[alt='frame2'] {
		max-height: 300px;
	}
</style>


# CodeEd

![icon](assets/codeed.png)

__CodeEd__ is built on a powerful code editor and developer tools. It was originally designed for application and unit development. Since 2020, it has been developed based on user needs, focusing on low energy consumption and ease of use. Today, _it is actively used in many projects_.

CodeEd is a fast, native desktop IDE for C and C++, with a debugger, a terminal and a form designer built in. It opens in about half a second and stays quiet while you think.

* __Version:__ 2.0.0
* __Platforms:__ macOS 13 and later, Linux, Windows
* __Download and source:__ [github.com/JackCampbell/CodeEd](https://github.com/JackCampbell/CodeEd)

![app](assets/codeed2-main.png)

## What's New in 2.0

* An __integrated terminal__, and a Process panel where you can type input into the program you run or debug.
* __Debugger:__ conditional breakpoints, turning breakpoints on and off, clearer markers, and the value of a variable when you rest the mouse on it.
* __C/C++:__ multiple cursors, Find References and Rename across the whole project, Spotlight search and a better Function Override dialog.
* __Code themes__ and __icon themes__, sharp on Retina screens.
* __Code templates__ with macros, including date and time.
* A __Claude__ panel: an AI assistant inside the IDE.
* A clang-format editor with a __live preview__, and redesigned Preferences and Project Settings.

## C/C++ Tools

CodeEd understands your C and C++ code: `.c`, `.cpp`, `.cc`, `.cxx`, `.h`, `.hpp`, `.hxx`, `.m` and `.mm` files.

### Auto Complete

Code completion suggests the members, functions and types that are valid at the cursor, so you write less and make fewer mistakes. It opens by itself after `.`, `->` and `::`, or with `Ctrl+Space`. In Preferences you can choose whether private members are listed and how the list is sorted.

![giphy](assets/codeed2-complete.png)

### Code Tip

When you open a parenthesis after a function, a small tip shows its parameters and highlights the one you are typing. `Ctrl+Shift+Space` shows it again.

![giphy](assets/codeed2-calltip.png)

### Diagnostics

Errors and warnings appear while you type, as a note under the line and in the __Diagnostics__ panel. A click on a row jumps to the problem, and fixes suggested by the compiler can be applied with one click.

![frame](assets/codeed2-diagnostics.png)

### Navigation and Refactoring

* __Jump to Declaration__ (`F4`) and __Copy Declaration__ (`Ctrl+G`).
* __Find References__ (`Shift+F4`): every use of a symbol in the project.
* __Rename Symbol__ (`F2`): renames a symbol everywhere it is used.
* __Outlines__: the classes and functions of the open file.
* __Function Override__: lists the virtual functions of the base classes you have not overridden yet, and adds the ones you pick.
* __Event Connect__: adds `wxWidgets` event handlers for you.

### Multiple Cursors

`Cmd`/`Ctrl` + click adds another caret, and `Alt` + drag selects a column. Typing, deleting and pasting happen at every caret at once.

### Spotlight

__Spotlight__ (`Ctrl+Shift+O`) finds any class, function or variable in the project as you type. Arrow keys move in the list and `Enter` opens the selection.

![dialog](assets/codeed2-spotlight.png)

### Code-Format

Code-formatter is a tool that automatically formats C/C++ code, allowing developers to focus on functionality rather than style issues during code reviews. Format a selection or the whole file with `Ctrl+Shift+F`.

Choose a ready style (LLVM, Google, Chromium, Mozilla, WebKit, GNU, Microsoft and more) or use the `.clang-format` file of your project. In __Project Settings > Clang Format__ you edit the settings next to a __live preview__. A right click lists every option, and a click adds it.

![frame](assets/codeed2-format.png)

### Debug

CodeEd has a graphical debugger built on LLDB. Set a breakpoint with a click in the margin, start with `Ctrl+Shift+R`, and step through your program line by line.

* __Start__ a program in the debugger, stop at `main()` right away, __attach__ to a running process, or debug a program on another machine.
* __Continue__ (`F9`), __Stop__ (`Shift+F9`), __Step Over__ (`F10`), __Step In__ (`F11`), __Step Out__ (`F12`) and __Run to Cursor__.
* __Breakpoints:__ give a breakpoint a __condition__ such as `i == 2`, or __turn it off__ without deleting it. Each kind has its own marker, and an arrow shows where the program stopped.
* __Call stack and threads__, with a status line that says where and why the program stopped.
* __Watches:__ local variables and your own expressions in a tree. Values that changed since the last step are shown in red.
* __Value tips:__ rest the mouse on a variable for 2 seconds and its value appears.
* __Input:__ the program runs in the Process panel, so programs that read from the keyboard can be debugged too.

![frame](assets/codeed2-debug.png)
![frame](assets/codeed2-breakpoints.png)
![dialog](assets/codeed2-bp-condition.png)

## Build and Run

This feature allows you to test the project you are working on after it has been compiled. Run configurations keep the program, its arguments and its working folder, and they still work when the project is moved to another folder.

* __Build__ (`Ctrl+B`), __Clean__, __Install__, __Run__ (`Ctrl+R`) and __Kill__ (`Ctrl+F9`).
* The __Process panel__ works like a terminal: build output in colour, and you can type answers to your program. `Ctrl+C` stops it.
* A __sound__ when a build succeeds or fails, if you want one.

![giphy](assets/codeed2-process.png)

## Terminal

A real shell inside the IDE (`Alt+T`), opened in the project folder. Programs such as `vim`, `less` and `htop` work as they do in any terminal.

![giphy](assets/codeed2-terminal.png)

## Projects

* __New projects__ for Makefile, CMake, Waf, Meson, SCons, Python, Node and Dart, or an empty one.
* Opens projects that use Makefile, CMake, Meson, Waf, SCons, or any folder. CodeEd reads your build files to know how each file is compiled, so code assist works without extra setup.
* __Project Settings__ (also from a right click on the project): run configurations, compiler arguments, debugger commands and code format.
* The __Recent__ panel lists the last 32 files of the project and opens each at the line you left. __Bookmarks__ are kept per project.
* __Find in Project__ searches every file and shows the matches in a list.

## Code Templates and Macros

__Code > Insert Code__ adds a ready piece of code at the cursor. Three templates come with CodeEd (Dialog Code, Panel Code and Custom View); you can edit them, reset them, and add your own in Preferences.

Templates, paths and run configurations can contain __macros__ such as `{{PROJECT_PATH}}`, `{{DATE}}` or `{{YEAR}}`. If a macro has no value yet, such as `{{CLASS_NAME}}`, CodeEd asks you for it.

## Claude

The __Claude__ panel brings Claude Code into the IDE. Ask questions about your code, or let Claude write it: your open documents are locked while Claude edits them, and its changes appear in the editor.

## Design And Resource

CodeEd includes a form designer for `wxWidgets` desktop applications. Place controls and sizers, set their properties and events, and CodeEd writes the C++ code for the form.

* The __resource editor__ adds images, files and window ids to your program, with previews.
* __Icon atlases__ keep many icons in one image, with sizes for Retina screens and a dark mode version.

![frame](assets/codeed2-design.png)
![frame](assets/code-resource.png)

## Themes

* __Code themes:__ Default, Dracula, One, Nord, Catppuccin, Tokyo Night, GitHub, Solarized, Gruvbox and High Contrast, each in dark and light. Save, import and share your own.
* __Icon themes:__ default, color, Lucide and Phosphor.
* The editor follows the system's dark or light mode, or you choose one.

![frame](assets/codeed2-style.png)
![frame](assets/codeed2-preferences.png)

## Makefile Support

Any folder with a `Makefile` opens as a project, with nothing to convert or set up.

* __Code assist from your Makefile:__ CodeEd asks `make` how each file is compiled (a dry run, nothing is built), so completion and error checking use the same flags, defines and include folders as your build. This happens each time the project opens; after you change the Makefile, __Run > Reload Cache__ (`Ctrl+Shift+K`) reads it again.
* __Build__ (`Ctrl+B`) runs `make all`, __Clean__ runs `make clean` and __Install__ runs `make install`. Builds can run in parallel on every CPU core, and a verbose option shows more detail from `make`.
* __New Project > Makefile__ creates a ready Makefile with `all`, `clean` and `rebuild` targets, and a `build` folder for object files.
* __File > Edit Build File__ opens the Makefile, with syntax colouring.
* The `make` program can be chosen in __Preferences > Paths__, for example `gmake` or a cross-compiler's make.

## CMake Support

CMake support allows you to build, automate, test, package and install software in a multi-platform environment.

![frame](assets/code-cmake.png)

## Javascript

Provides support for nodejs projects with a Javascript runtime environment. Provides autocompletion and function signature at coding time.

![giphy](assets/code-node-autocompletion.gif)
![giphy](assets/code-node-calltip.gif)

## Python

Provides support for projects with Python3 runtime environment. Provides autocompletion and function signature at coding time.

![giphy](assets/code-python-autocompletion.gif)
![giphy](assets/code-python-calltip.gif)

## Documents

![giphy](assets/code-markdown.gif)

* `Markdown` with a live preview.
* `Sqlite3` databases: browse tables and run SQL queries.
* `GLSL` shaders.
* A `Hex` editor for binary files.
* `SVG` with a live preview, `CSV` as a table, and an image viewer.
* Syntax colouring for TypeScript, Dart, Java, C#, Perl, shell scripts, assembly, Arduino, HTML, CSS, JSON, YAML, XML, CMake and Makefile files.
* Printing with syntax colours, and a print preview.

![frame2](assets/code-sqlite3.png) ![frame2](assets/code-hex.png)

## Keyboard Shortcuts

| Action | Shortcut |
| ------ | -------- |
| Build / Run / Debug | `Ctrl+B` / `Ctrl+R` / `Ctrl+Shift+R` |
| Continue / Stop | `F9` / `Shift+F9` |
| Step Over / In / Out | `F10` / `F11` / `F12` |
| Auto Complete / Signatures | `Ctrl+Space` / `Ctrl+Shift+Space` |
| Jump to Declaration / Find References | `F4` / `Shift+F4` |
| Rename Symbol | `F2` |
| Format | `Ctrl+Shift+F` |
| Comment | `Ctrl+/` |
| Spotlight | `Ctrl+Shift+O` |
| Add Watch | `Ctrl+U` |
| Terminal / Logger / Debug panel | `Alt+T` / `Alt+L` / `Alt+D` |

![dialog](assets/codeed2-about.png)

# License

Move to [here](https://github.com/JackCampbell/CodeEd/blob/master/LICENSE)

# Contact

---

| ------------------------------------------ | ------------------------------------------------------ | ----------------------------------------- |
| [E-mail](mailto:b.firat.ozdemir@gmail.com) | [Linkedin](https://www.linkedin.com/in/bfiratozdemir/) | [Github](https://github.com/JackCampbell) |


> © 2021. B. Firat OZDEMIR. All rights reserved.


