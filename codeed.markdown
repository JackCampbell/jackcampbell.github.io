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

CodeEd is a native desktop IDE written in C++17 with `wxWidgets`. It uses `libclang` for C/C++ code intelligence, the `LLDB API` for debugging, `clang-format` for formatting and `libvterm` for real terminals, and it ships its own form designer and resource editor for `wxWidgets` applications. It starts in about half a second and uses almost no CPU while idle.

* __Version:__ 2.0.0
* __Platforms:__ macOS (13.0 and later), Linux (GTK 3), Windows
* __Source code:__ [github.com/JackCampbell/CodeEd](https://github.com/JackCampbell/CodeEd)

![app](assets/code-main2.png)

## What's New in 2.0

* __Integrated terminal__ with a real shell, and a __Process panel__ that is a terminal too: build output in colour, and you can type input into the program you run or debug.
* __Debugger:__ conditional breakpoints, enabling and disabling breakpoints, new margin markers, a status line, and __value tooltips__ when the mouse rests on a variable.
* __C/C++:__ multiple cursors, Find References and Rename Symbol across the project, a better Function Override dialog and Spotlight search.
* __Code themes__ (Dracula, One, Nord, Catppuccin, Tokyo Night, GitHub, Solarized, Gruvbox, High Contrast) and __icon themes__ (default, color, Lucide, Phosphor), sharp on Retina screens.
* __Insert Code templates__ with macros, including date and time macros.
* __Claude panel__: an AI assistant inside the IDE.
* __Resource editor:__ icon atlases with 1x, 2x, 3x and dark variants.
* A clang-format editor with a __live preview__, new Preferences and Project Settings dialogs, and many reworked panels.

## C/C++ Tools

This IDE application provides a number of features in the C/C++ environment. They work with `.c`, `.cpp`, `.cc`, `.cxx`, `.h`, `.hpp`, `.hxx`, `.m` and `.mm` files.

### Auto Complete

Code completion is a feature aimed at enhancing efficiency in the software development process. This process involves taking an (incomplete) source file while determining where the user is actively editing that file. In this context, code completion suggests syntactically and semantically valid constructs that the user may find useful at that specific point in the source code. These suggestions not only accelerate the writing of code but also help ensure that users utilize the correct syntax and structures, reducing the likelihood of errors. Thus, it enables developers to work more efficiently and minimizes time lost in complex projects.

In the settings you can choose whether inaccessible or unavailable members are listed, whether fix-it completions are offered, and whether the list is sorted.

![giphy](assets/code-autocomplete1.gif)
![giphy](assets/code-autocomplete2.gif)


### Code Tip

This feature ensures that the functions within the source files of the project are called correctly and that default arguments are easily visible to the user. Additionally, when an unclosed parenthesis is encountered for a function, a small window opens to provide information about the function's parameters. This window helps developers by showing which arguments are expected, thereby accelerating the coding process and aiding in error prevention. As a result, users can create their code more effectively and make the most of the available functions.

![giphy](assets/code-calltip1.gif)

### Diagnostics

This feature instantly informs the software developer of any errors or warnings that may occur during the operation of the application. Errors are presented in a list format along with a diagnostic panel, allowing developers to quickly identify and resolve issues. This list is enriched with error codes and descriptions, enabling developers to more easily understand the root cause of the problem. Additionally, users can customize this feature in the application settings, adjusting the appearance and behavior of notifications to suit their needs. This ensures a more efficient development process overall.

Errors and warnings are also shown as notes under the line they belong to, and fix-its suggested by the compiler can be applied directly.

![giphy](assets/code-diagnostic1.gif)

### Navigation and Refactoring

* __Jump to Declaration__ (`F4`) and __Copy Declaration__ (`Ctrl+G`).
* __Find References__ (`Shift+F4`): every use of a symbol in the whole project.
* __Rename Symbol__ (`F2`): renames a symbol everywhere it is used.
* __Symbol Jump__ and __Symbol Declare__, __Inclusion List__ (the headers a file pulls in) and __Cursor Info__.
* __Function Override__: lists the virtual functions of the base classes that are not overridden yet. Select several and they are added as `void Draw() const override;` with the right indentation.
* __Event Connect__: generates `wxWidgets` event bindings.

### Multiple Cursors

`Cmd`/`Ctrl` + click adds another caret, `Alt` + drag makes a column selection. Typing, deleting and pasting happen at every caret at once.

### Build Command Database

A build database comprehensively contains the arguments used for compiling files within a project. For each file in the database, details about the working directory or command line used for the compiler call can be queried, providing developers with flexibility in managing the compilation process. This structure ensures that the source files in the project are accurately translated into C/C++ language while also ensuring that all components of the project work in harmony. Consequently, developers can proactively identify potential issues they might encounter during the compilation phase and take the necessary measures to maintain the integrity of the project.

CodeEd writes `compile_commands.json` from the build system (Makefile, CMake, Meson, Waf, SCons or Bear). Extra arguments can be added for the whole project or for a single file, and they can be changed while you work, without reopening the project.

### Serialization

This feature serializes the system files associated with your projects, enabling faster translation of source files. For a more efficient compilation process, you need to add the precompiled header file to your project and activate this feature in the application settings. Whenever any changes are made, the precompiled header file is updated, resulting in the re-serialization of the system files. This process significantly reduces compilation time, allowing developers to work more quickly and enhancing the overall performance of your project.

The precompiled header is also rebuilt when the compile flags change (for example `-Og` to `-O0`), and when it cannot be read any more, CodeEd rebuilds it and tries again on its own.

### Indexer

This feature indexes the classes and functions found while navigating through the source files in the project in a cache environment. The indexing process enables quicker and more efficient access to the source code, allowing developers to instantly retrieve the information they need. As a result, the coding process accelerates, enabling developers to work more effectively on their projects.

__Spotlight__ (`Ctrl+Shift+O`) searches every symbol of the project. Exact matches come first, then names that start with what you typed. Arrow keys move in the list while you type, and `Enter` opens the selected symbol.

![dialog](assets/code-spotlight.png)

### Code-Format

Code-formatter is a tool that automatically formats C/C++ code, allowing developers to focus on functionality rather than style issues during code reviews. In addition to making your code neat and readable, formatting your C/C++ code is crucial for enhancing the efficiency of the project process. This not only saves time for you but also for your reviewers. The CodeEd application utilizes the powerful clang-formatter API to carry out this task. Users can choose from specific available formats in the settings dialog or create their own custom format by reading the `.clang-format` file within the project. This ensures consistent styling across every project, thereby improving code quality.

Built-in styles: JackCampbell, LLVM, Google, Chromium, Mozilla, WebKit, GNU and Microsoft. The project's own settings are edited in __Project Settings > Clang Format__, next to a __live preview__ of formatted code. A right click on the settings lists every clang-format option; options with fixed values open as submenus, and a click adds the option to the end. Mistakes in the settings are shown under the preview.

![giphy](assets/code-format.gif)

### Debug

In general, a debugger is a computer program that assists developers in testing and debugging other programs. `LLDB` and `GDB` are two of the most popular and powerful debuggers available. CodeEd integrates the `LLDB API`, providing users with comprehensive debugging capabilities. This integration allows developers to identify and resolve issues in their code more quickly, thereby accelerating their development processes. The debugging process is crucial for enhancing software quality and improving user experience.

![giphy](assets/code-debug.gif)

What the CodeEd debugger offers:

* __Start__ a program in the debugger, stop at `main()` right away, __attach__ to a running process, or debug on another machine with `lldb-server` (remote debugging).
* __Continue__ (`F9`), __Stop__ (`Shift+F9`), __Step Over__ (`F10`), __Step In__ (`F11`), __Step Out__ (`F12`) and __Run to Cursor__.
* __Breakpoints:__ a click on the margin sets one. A breakpoint can have a __condition__ such as `i == 7`, which can be changed while the program runs, and it can be __disabled__ without deleting it. Normal, conditional and disabled breakpoints have their own markers, and an arrow marks the line where the program stopped.
* __Call stack and threads:__ every thread and frame with its file and line, a status line that says where and why the program stopped, and Copy Backtrace.
* __Watches:__ arguments, local variables, return values and your own expressions in a tree. Members of classes and containers open on demand.
* __Value tooltips:__ rest the mouse on a variable for 2 seconds and its value appears, for example `pt (Point) = {x = 3, y = 4}`. This works for `a.b` and `p->x` too, and never runs code of the program.
* __Input and output:__ the program runs in the Process panel's terminal, so programs that read from `stdin` can be debugged as well.
* __LLDB commands:__ a console for LLDB commands, and commands that run at the start of every session.

> When I first started coding I didn't realize how important debuggers were and thought I could accomplish anything with tracing (agreed, this was on unix and the debugger was GDB). But once you learn how to properly use a graphical debugger, you don't want to go back to printing expressions.

![dialog](assets/code-debug2.png)
![dialog](assets/code-watch.png)
![dialog](assets/code-breakpoints.png)

## Process

This feature allows you to test the project you are working on after it has been compiled, providing significant convenience in your software development process. The testing process is initiated by the configuration specified by the user; this enables developers to quickly evaluate their projects under different scenarios. Additionally, the configuration arguments and the target file specified by the macro remain consistent, even if the project is moved, thereby providing flexibility to test the project in various environments.

* __Build__ (`Ctrl+B`), __Clean__, __Install__, __Run__ (`Ctrl+R`) and __Kill__ (`Ctrl+F9`).
* __Run configurations:__ program, arguments, working folder, build arguments and build type, and options such as save all files, clear the output, post build, parallel build and stop at `main()`. The dialog shows the exact command that will run, with all macros expanded.
* The Process panel is a __terminal__: colours and progress bars appear as in a real terminal, and you can type answers to the program. `Ctrl+C` stops it. Every command ends with its exit code.
* A __sound__ when a build succeeds or fails: a system sound, a beep or nothing.

![giphy](assets/code-process.gif)

## Terminal

A real shell inside the IDE (`Alt+T`), opened in the project folder. Full-screen programs such as `vim`, `less` and `htop` work, with 256 colours, Unicode, mouse selection, copy and paste, and 5000 lines of history.

## Projects

* __New projects__ for Makefile, CMake, Waf, Meson, SCons, Python, Node and Dart, or an empty one.
* Opens projects that use Makefile, CMake, Meson, Waf, SCons or Bear, or any folder.
* __Project Settings:__ run configurations, clang arguments, LLDB commands and clang-format settings, also from a right click on the project in the Project panel.
* The __Recent__ panel lists the last 32 files of the project and opens them at the line you left. __Bookmarks__ are kept per project too.
* __Find in Project__ with match counts, skipping binary files and folders such as `.git`.

## Code Templates and Macros

__Code > Insert Code__ adds a ready piece of code at the cursor. Dialog Code, Panel Code and Custom View come with CodeEd; they can be edited and reset, but not deleted. You can add your own templates in Preferences.

Templates, paths and run configurations can contain __macros__ such as `{{PROJECT_PATH}}`, `{{USER_NAME}}`, `{{DATE}}` or `{{YEAR}}`. A macro that has no value yet, such as `{{CLASS_NAME}}`, is asked for when the template is inserted.

## Claude

The __Claude__ panel runs Claude Code inside the IDE. Ask questions about your code, or let Claude write code: in code mode, the open documents are locked while Claude edits them, and its changes appear in the editor.

## Design And Resource

This feature supports application development and user-friendly desktop form design with the `wxWidgets` environment, providing developers with a powerful platform. The flexibility and functionality offered by `wxWidgets` allow users to create attractive and effective interfaces. This IDE has been developed using these powerful tools, making the application development process more efficient and enjoyable for users.

* The __designer__ knows 69 controls and sizers, has a property and event editor, and generates a C++ header for each form.
* The __resource editor__ embeds bitmaps, raw files and window ids into the program, with previews.
* __Icon atlases__ keep many icons in one image, with 1x, 2x and 3x sizes for Retina screens and a dark variant for dark mode.
* Code for forms and resources can also be generated from the command line: `CodeEd --generate Form.wxui Resource.wxrc`.

![frame](assets/code-resource.png)
![frame](assets/code-design.png)

## Themes

* __Code themes:__ Default, Dracula, One, Nord, Catppuccin, Tokyo Night, GitHub, Solarized, Gruvbox and High Contrast, each in dark and light. You can save, import and export your own.
* __Icon themes:__ default, color, Lucide and Phosphor.
* The editor follows the system's dark or light mode, or you can choose one. The minimap uses the same colours as the editor.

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

* `Markdown` format support for documentation in your project, with a live preview.
* Support for `Sqlite3` format for database analysis in your project, with a table browser and an SQL query panel.
* Supports `GLSL` to provide more direct control over the graphics pipeline in projects that use graphics processing.
* `Hex Edit` support for allowing manipulation of the underlying binary data that make up a computer file.
* `SVG` source with a live preview, `CSV` as a table, and an image viewer.
* Syntax colouring for TypeScript, Dart, Java, C#, Perl, shell and batch scripts, assembly, QuakeC, Arduino, HTML, CSS, JSON, YAML, XML, CMake, Makefile and Meson files.
* Printing with syntax colours and a print preview.
* `Language Server Protocol` (LSP) support. (experimental)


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

![dialog](assets/code-about.png)

# License

Move to [here](https://github.com/JackCampbell/CodeEd/blob/master/LICENSE)

# Contact

---

| ------------------------------------------ | ------------------------------------------------------ | ----------------------------------------- |
| [E-mail](mailto:b.firat.ozdemir@gmail.com) | [Linkedin](https://www.linkedin.com/in/bfiratozdemir/) | [Github](https://github.com/JackCampbell) |


> © 2021. B. Firat OZDEMIR. All rights reserved.


