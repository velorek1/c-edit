# The history of C-EDIT (2018–2026)

C-EDIT is a text editor for Linux, written in C by Raúl Sanguiao (Velorek1), with the appearance and keyboard-driven interface of the old MS-DOS `EDIT.COM`. Development began in C and Vim in 2018. Over the years, a small experiment in drawing menus in a terminal grew into a text editor with its own screen buffer, widgets, file browser and editing engine.

From the beginning, the defining design choice was to build the terminal user interface from scratch, without ncurses. This gave the project control over how characters were displayed, how menus responded to the keyboard and how the screen was redrawn. Much of its history is the story of gradually building the infrastructure needed to make that interface work as a real editor.

The public repository began on **3 February 2018**. By **22 November 2026**, it had accumulated 308 commits on `master`, including contributions from other developers. The [first commit](https://github.com/velorek1/c-edit/commit/88619b9) and the [latest revision at the time of writing](https://github.com/velorek1/c-edit/commit/350f151) bookend the history described here.

## 2018 — From a terminal experiment to a text editor

The first program in the repository was called `test1.c`. It demonstrated a menu bar with File, Options and Help menus, pop-up windows and keyboard navigation. There are hints of even earlier experiments in the source, including a circular-list menu implementation with a comment dated August 2017. [Original source upload, 3 February 2018](https://github.com/velorek1/c-edit/commit/38e8237).

Three ideas shaped the early implementation.

- **Direct terminal control.** The `c_cool.c` library set terminal input modes with `termios`, obtained terminal dimensions with `ioctl`, and used ANSI escape sequences to move the cursor and change colors.
- **A screen buffer in memory.** Each screen cell was represented by a node containing a character and its foreground and background colors. A saved copy of the screen could be restored after closing a window, and comparing the buffers allowed changed cells to be redrawn selectively.
- **Circular linked lists for menus.** Menu entries carried their own labels, display coordinates and selection colors, along with links to the previous and next entries. The circular structure made it natural to wrap around the ends of a menu.

These techniques formed the basis of C-EDIT's interface. In March, the demo became `cedit.c`, the screen-buffer code was separated into its own module, and a keyboard-driven editor began to take shape. The author's blog post of 4 March 2018 records the inspiration from MS-DOS EDIT and describes the early display, input and menu experiments. Nonblocking keyboard checks, cursor animation and detection of terminal resizing were developed as part of this phase. [2018 blog post](https://oldstuff286.blogspot.com/2018/03/c-edit-in-progress.html), [March source revisions](https://github.com/velorek1/c-edit/commit/e33ccb6), [keyboard and editor loop](https://github.com/velorek1/c-edit/commit/825ea4e).

![Early C-EDIT terminal interface with the Options menu open](https://raw.githubusercontent.com/velorek1/c-edit/400a76a97bd4e353c897912a55745666e69d3069/ceditor.png)

*March 2018. The original interface already had the characteristic blue editing area, drop-down menu bar and status line.*

By the summer, the focus had shifted to working with text files. A separate, fixed-size text buffer was introduced in August, initially designed for 400 lines of 400 characters. It held the document contents independently of the visible screen and could be written to a file. A file-open dialog with a scrollable directory listing was introduced around the same time. Window widgets, text input and confirmation dialogs were extracted into reusable routines. [File browser, 30 July](https://github.com/velorek1/c-edit/commit/f4eb4e7), [first fixed text buffer, 1 August](https://github.com/velorek1/c-edit/commit/41da7be), [UI widgets, 4 August](https://github.com/velorek1/c-edit/commit/a501c54).

The rest of the year brought practical improvements, including selectable color schemes, early support for accented characters, a separate keyboard module, inline editing, a Help screen and animations. Flickering and cursor behavior were recurring concerns, as the visual quality of the editor depended on when and how often the terminal was updated. [Colors](https://github.com/velorek1/c-edit/commit/70a3304), [keyboard handling](https://github.com/velorek1/c-edit/commit/7607b0b), [inline editing](https://github.com/velorek1/c-edit/commit/639d837).

## 2019 — Building the foundations

The second year was about making the original ideas more reusable and accommodating larger documents. In January, `cedit.cfg` was added to remember the selected color scheme. In February, the editing buffer was redesigned, and windows gained dynamic shadows calculated using the screen underneath them. [Configuration file](https://github.com/velorek1/c-edit/commit/18a1f4e), [buffer and window shadows](https://github.com/velorek1/c-edit/commit/0881c1c).

A particularly important milestone was vertical scrolling on 9 February. Separating the cursor's document position from the visible editor area made it possible to move through a file beyond the first screen. Page Up, Page Down, a scroll indicator and a percentage readout followed. The intended text capacity eventually reached 3,000 lines and 500 characters per line, although the implementation still used a statically allocated buffer. [Vertical scrolling](https://github.com/velorek1/c-edit/commit/4dc2234), [page navigation](https://github.com/velorek1/c-edit/commit/d93c1f9), [scroll percentage](https://github.com/velorek1/c-edit/commit/987b08f).

The source was also reorganized. Terminal input was consolidated around `readch()`, and the terminal library was renamed from `c_cool` to `rawterm`. File operations were separated into `file_basics.c`. In April, the naming became closer to today's layout, with modules such as `rterm`, `scbuf`, `keyb`, `opfile` and `fileb`, and the editor's entry point became `main.c`. [Terminal library](https://github.com/velorek1/c-edit/commit/a0934af), [file operations](https://github.com/velorek1/c-edit/commit/b01af7c), [module reorganization](https://github.com/velorek1/c-edit/commit/cba6556).

There was already an experiment with a dynamic text buffer in April 2019. The short-lived `edit_buffer.c` module represented text as linked character nodes. It was removed later that month while the editor continued using its fixed buffer. The idea of allocating document storage dynamically would return in a different form several years later. [Early buffer experiment](https://github.com/velorek1/c-edit/commit/3f69f6e).

Development also began to benefit from outside contributions. Luis Colorado (`mojadita`) improved the Makefile so that only modified source files needed recompilation and added a `.gitignore` for build artifacts. Several April commits addressed memory leaks, with a Valgrind-assisted pass after one attempted fix was reverted. [Build improvements, PR #5](https://github.com/velorek1/c-edit/pull/5), [Valgrind fixes](https://github.com/velorek1/c-edit/commit/9e65fd6).

## 2020–2021 — Making the interface feel alive

The 2020 work concentrated on the look and feel of the editor. Its windows acquired a more consistent design, including title bars and themed dialogs. Scrolling was made smoother, and the file-open dialog gained the ability to type a filename directly. Credits and other animations gave the program a distinctive personality. [Window redesign](https://github.com/velorek1/c-edit/commit/bf3b6f2), [scroll improvements](https://github.com/velorek1/c-edit/commit/8baa860), [file dialog](https://github.com/velorek1/c-edit/commit/00fa477).

![C-EDIT in March 2020 with the File menu open over testbuf.c](https://raw.githubusercontent.com/velorek1/c-edit/03c6c14c03d1024156274b3db3e719a8ebb9fe4c/cedit3.jpg)

*March 2020. The redesigned interface is shown editing `testbuf.c`, with the File menu open.*

Responsiveness was another concern. In September 2020, `kbhit()` was changed to check the number of bytes waiting for input using `ioctl(FIONREAD)`. In April 2021, a dedicated millisecond timer module, `tm.c`, was introduced to drive animation and periodic screen updates. Home and End handling was added as well. This made timing an explicit part of the editor's architecture, reducing its reliance on the speed of the main loop. [Keyboard input revision](https://github.com/velorek1/c-edit/commit/94cdd4f), [timer and navigation keys](https://github.com/velorek1/c-edit/commit/57cac5a).

On 17 April 2021 the project adopted the MIT license. In August, Meco Man (`mysterywolf`) contributed a source-formatting pass that helped make the growing C codebase easier to read. [MIT license](https://github.com/velorek1/c-edit/commit/404de6f), [formatting contribution, PR #9](https://github.com/velorek1/c-edit/pull/9).

## 2021–2023 — Experiments beyond the main repository

As the editor grew, its original fixed buffer and tightly coupled main program increasingly constrained further development. Two companion projects became important to its evolution.

- [**ceditbuf**](https://github.com/velorek1/ceditbuf) was created in August 2021 as a test environment for a dynamic editing buffer built around a collection of lines. It allowed the author to experiment with new storage and editing routines while preserving the original demo. Its August 2023 revision also introduced a more general listbox, shared global state and revised rendering and interface code. [First dynamic-buffer experiment](https://github.com/velorek1/ceditbuf/commit/e125f90), [2023 revision](https://github.com/velorek1/ceditbuf/commit/e076111).
- [**lynx**](https://github.com/velorek1/lynx), begun in September 2021, explored the terminal-interface components independently. The main C-EDIT README reported a screen-buffer rewrite in 2022 and progress on polling issues in 2023. Lynx's March 2024 revision formalized the use of `poll()` with a timeout for keyboard input, allowing the program to wait for input between timed screen updates without continuously checking the keyboard in a busy loop. [2022 C-EDIT update](https://github.com/velorek1/c-edit/commit/d8bd895), [Lynx's timer and input revision](https://github.com/velorek1/lynx/commit/3c83a2d).

During 2022 and 2023, the main repository's changes were confined to the README and development notes. The author was actively developing the underlying ideas in these companion repositories. The older editor is preserved in [C-editold](https://github.com/velorek1/C-editold), where the earlier snapshot was published on 28 August 2024. The archive retains the earlier editor code and interface, including the static buffer.

## 2024 — The dynamic buffer and the return to C-EDIT

The biggest architectural transition came in 2024. Between March and August, work in `ceditbuf` consolidated menu and file-picker widgets, developed file-loading and saving routines, and refined horizontal scrolling, line splitting and backspace behavior. On **28 August 2024**, the experimental code was integrated into C-EDIT and the README described the resulting editor as alpha. [Listbox consolidation](https://github.com/velorek1/ceditbuf/commit/7bd142e), [horizontal scrolling work](https://github.com/velorek1/ceditbuf/commit/dcab27b), [integration](https://github.com/velorek1/c-edit/commit/b89ebd0), [alpha announcement](https://github.com/velorek1/c-edit/commit/4cc8970).

The most consequential change was the document representation. The old editor reserved a fixed array for the entire text buffer. The new one, implemented in `edbuf.c`, allocates line nodes as needed. Each `VLINES` node has an index, a link to the next line, and an array of 512 character records. A `CHARBUF` record stores a character, an optional extra byte for special characters, and a display attribute. This gave the program a natural structure for inserting, deleting, splitting and joining lines while retaining direct control over how text appears on screen. The new buffer retains the fixed per-line size and a 100,000-line loading guard.

The integration also clarified the two major kinds of memory used by C-EDIT. `scbuf.c` represents the terminal's visible character cells, including their colors, while `edbuf.c` stores the actual document. `editor.c` bridges them by handling edits, moving text between the document and screen, and converting the buffer to and from files. The change allowed `main.c` to shrink from roughly 1,866 lines to 584 at the integration point, with menu handling, editor operations and global state extracted into dedicated modules. [New source tree](https://github.com/velorek1/c-edit/tree/b89ebd0/src), [buffer definition](https://github.com/velorek1/c-edit/blob/b89ebd0/src/edbuf.h).

The code reflects a recurring preference for simple, explicit data structures. The screen-cell and line-list headers credit Brian Kernighan and Rob Pike's *The Practice of Programming* (1999) as an influence on their linked-list routines. The benefit of revisiting those structures became clear in September 2024, when Mart G (`Maato`) optimized screen creation. By constructing the linked list from the front in reverse index order, the allocation routine went from quadratic to linear time while preserving the order of the screen cells. [Performance contribution, PR #10](https://github.com/velorek1/c-edit/pull/10).

The alpha also brought rudimentary syntax coloring, horizontal and vertical scrollbars, updated Help and About dialogs, the Delete key, and additional compiler-compatibility changes. The README recorded that the editor worked in Termux, widening its reach to Android terminal users. [Scrollbars](https://github.com/velorek1/c-edit/commit/d1ab598), [Delete key](https://github.com/velorek1/c-edit/commit/cef44ae), [Termux note](https://github.com/velorek1/c-edit/commit/16454e2).

## 2025–2026 — Refining the alpha

The work of August and September 2025 built on the dynamic-buffer version. Status-bar updates were consolidated to reduce flickering. Page Up, Page Down, Home and End were restored in the new editing engine. ANSI alternate-screen handling was added, along with routines for detecting potentially binary files. [August 2025 update](https://github.com/velorek1/c-edit/commit/b8ba834).

New confirmation dialogs made some file-handling paths more protective. The editor began tracking whether the document had been modified, introduced warnings for opening binary files through its file dialogs, and offered to save or discard modifications when exiting with Escape. These changes laid the groundwork for more dependable file handling. [September 2025 dialogs](https://github.com/velorek1/c-edit/commit/0d3b94c).

In 2026, the focus was on cleanup and correctness. A January revision removed redundant initialization in the editor module. The November revision corrected a `memset()` that had been clearing only the size of a pointer instead of the temporary line it pointed to, removed an accidentally shadowed temporary-line variable and simplified filename handling. The Help text was also revised to commemorate the project's beginnings in C and Vim in 2018. [January 2026 cleanup](https://github.com/velorek1/c-edit/commit/2533698), [November 2026 fixes](https://github.com/velorek1/c-edit/commit/350f151).

## Where C-EDIT stands today

Eight years of development have produced a recognizable editor and a small terminal UI toolkit. Its hand-drawn interface, circular menu lists, independent screen and document buffers, and millisecond timing are all part of its identity. The design has evolved considerably, yet the 2018 aim of recreating the feel of a DOS-style editor directly in a modern terminal is still visible in the code.

C-EDIT remains an alpha project. Its documented priorities include finishing menus and dialogs, implementing a full read-only mode, extending UTF-8 support throughout the editor buffer, adding text selection and copy/cut/paste, improving keyboard portability and addressing remaining glitches. Some of these are longstanding ambitions that survived the transition from the demo to the dynamic-buffer version. [Current README and outstanding work](https://github.com/velorek1/c-edit/blob/350f151/README.md).

The maintainer has been reluctant to introduce major AI-driven changes to a project developed through years of experimentation and hands-on programming. In December 2026, the author is considering whether AI-assisted development could help bring the remaining work to completion. That work will draw on nearly nine years of experiments, incremental improvements and decisions that give C-EDIT its own character.

---

*Historical scope.* This account follows the 308 commits reachable from `master` at [`350f151`](https://github.com/velorek1/c-edit/commit/350f151) (22 November 2026), including the early source uploads, historical READMEs and contributions. It also draws on the author's 2018 blog post and the Git histories of `ceditbuf`, `lynx` and `C-editold` to reconstruct the development that happened outside the main repository. The account was compiled in December 2026.
