This is the user manual for ECB version 2.40.

ECB stands for "Emacs Code Browser". While (X)Emacs already has good **editing** support for many modes, its **browsing** support is somewhat lacking. That's where ECB comes in: it displays a number of informational windows that allow for easy source code navigation and overview.

The informational windows can contain:

The informational windows can contain:

* A directory tree
* A list of source files in the current directory (with full support and display of the VC-state)
* A list of functions/classes/methods/etc. in the current file. (ECB uses CEDET-semantic, Imenu or tags for getting this list so all languages supported by any of these tools is automatically supported by ECB too)
* A history of recently visited files (group able by several criteria)
* A direct and auto-updated eco-window for semantic-analyzer for context analysis of source code
* Speedbar support for conveniently navigating or operating on another frame
* A _compilation_ window used for compilation and the use of other command-line utilities such as help, grep, etc.

As an added bonus, ECB makes sure to keep these informational windows visible, even when you use C-x 1 and similar commands.

While ECB comes with a number of ready-made window layouts to choose from, the window layout is configurable to your desires.

**NOTE:** Experienced ECB users find a complete alphabetical list of all commands and user-options in [[Interactive ECB commands|Interactive-ECB-commands]] and [[Customizable options|Customizable-options]].

The latest version of ECB can always be found at ECB-Home Github page (<http://ecb-home.github.io/ecb/>).

To send bug reports, or participate in discussions about ECB, use the [Issues](https://github.com/ecb-home/ecb/issues) mechanism for the ECB Github project.  

**NOTE:** The mailing list ecb-list@lists.sourceforge.net via http://lists.sourceforge.net/lists/listinfo/ecb-list is now **deprecated**.

* [[Install and first steps|Install-and-first-steps]]: Installing ECB and first steps
* [[Overview|Overview]]: Compact introducing of basic concepts
* [[Manual usage|Manual usage]]: How to use this manual
* [[ECB-windows|ECB-windows]]: Description of all ECB-windows of ECB
* [[Activation and Deactivation|Activation and Deactivation]]: How to start and end ECB
* [[Usage of ECB|Usage of ECB]]: How to use ECB
* [[Customizing|Customizing]]: How to customize ECB
* [[Submitting problem report|Submitting-problem-report]]: What to do when problems occur
* [[Upgrading|Upgrading]]: Upgrading and downloading packages
* [[Common use-cases|Common-use-cases]]: Useful hints and tips
* [[Elisp programming|Elisp-programming]]: Entry points for Elisp programmers
* [[Conflicts and bugs|Conflicts-and-bugs]]: Known Conflicts with other packages and bugs
* [[FAQ|FAQ]]: Frequently asked questions
* [[Command Index|Command-Index]]: Index for interactive commands
* [[Option Index|Option-Index]]: Index for user options
* [[Concept Index|Concept-Index]]: Index for concepts and terms
