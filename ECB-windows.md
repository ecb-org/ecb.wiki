# All ECB-Windows of ECB

ECB displays a number of informational windows that allow for easy source code navigation and overview. These informational windows are called _ECB-Windows_. Each ECB-window is displayed in its own special window/buffer which is dedicated and read-only.

There are some “basic” ECB-windows (e.g. for browsing directories and sources) and some “add-on” ECB-windows for special purposes like displaying the definition of the current symbol under point. This chapter describes all ECB-windows of ECB in detail.

## The basic ECB-Windows of ECB

ECB offers basic ECB-windows for browsing directory-structures, files of a directory and contents of source-files (e.g. methods and variables). These basic ECB-windows are build from a special class of ECB-windows, called tree-buffer. See [[Tree-buffer basics]] for more details about the functionality of tree-buffers. See [[Tree-buffer styles]] to get an impression about the look & feel of these tree-buffers.

In the following subsections these basic ECB-windows of ECB will be explained in detail.

In the following subsections these basic ECB-windows of ECB will be explained in detail.

* [[Tree-buffer basics]]: General introduction into tree-buffers
* [[Tree-buffer styles]]: Displaying the trees with different styles
* [[ECB Directories-window]]: Contents of the ECB Directories-window
* [[ECB Sources-window]]: Contents of the ECB Sources-window
* [[ECB Methods-window]]: Contents of the ECB Methods-window
* [[ECB History-window]]: Contents of the ECB History-window



### ECB Directories-Window

The ECB directories interactor is for browsing directories. The direct children of the invisible root-node are called _source-path_ and can be defined with the option `eco-source-path`. Each source-path is the starting-node of the complete directory-structure below this path and can be browsed with the directories-interactor.

When a sources ECB-window is contained in the current layout then per default only directories and subdirectories are displayed in the directories tree-buffer (the source-files are displayed in the sources tree-buffer - see [[ECB Sources-window]]) but this can be changed with the option `ecb-show-sources-in-directories-buffer`.

#### Usage of the Directories ECB-Window

* Select directories (and - if enabled - source files) in the _ECB-Directories_ buffer by clicking a mouse button on the directory name or by hitting RETURN when the cursor is placed on the item line, see [[Usage of ECB]].

    IMPORTANT: If you use the POWER-click (i.e. hold down the SHIFT-key while clicking with the primary mouse button (see [[Using the mouse]]) or RETURN (see [[Using the keyboard]])) on a directory node in the this buffer then the directory-contents-cache for this directory will be refreshed and actualized.

* Directory names with a “[+]” symbol after (or before) them can be expanded/collapsed by clicking on the symbol, pressing the TAB key (see [[Using the keyboard]]) when the cursor is placed on the package line or clicking a mouse button on the item, see [[Using the mouse]].
* Right clicking on an item will open a popup menu where different operations on the item under the mouse cursor can be performed. This popup-menu offers operations for version-control, dired, grep, some file-operations like creating a directory and commands to make a directory a source-path in the sense of `ecb-source-path`.
* Pressing F2 will open the ECB customization group (see [[Customizing]]) in the edit window. F3 shows the online help in the edit-window. Pressing F4 in the ECB-directories buffer will offer adding a new source-path.

When source-files-nodes are displayed in the directories-buffer (see `ecb-show-sources-in-directories-buffer`) then for these nodes all descriptions of section [[ECB Sources-window]] are valid.

**** Activating/Displaying the Directories ECB-Window

Either use one of the predefined layouts which contain the directories ECB-window (see [[Changing the ECB-layout]]) (e.g. via `C-c . l c`) or create a new ecb-layout via the command `eco-create-new-layout` and add a buffer of type “directories” into this new layout (see [[Creating a new ECB-layout]]).

**** Customizing the Directories ECB-Window

See [[ecb-directories]] for a list of all options currently available for customizing this ECB-windows to your needs.

*** ECB Sources-Window

ECB offers an ECB-window for displaying source-file-names of a certain directory: The sources-window. It displays all source-file names of the currently selected directory of the directories-ECB-window (see [[ECB Directories-window]]).

The history-tree-buffer is a “flat” tree-buffers means all nodes are direct children of the invisible root-node and can not be expanded.

**** Usage of the ECB-Sources-Window

* Source files can be selected by clicking with the primary mouse button (see [[Using the mouse]]) or hitting RETURN (see [[Using the keyboard]]) on the source row in the -ECB-Sources-window-. The buffer of the selected source-file will be displayed in an edit-window - which one depends on the setting in `ecb-mouse-click-destination`.

    IMPORTANT: If you use the POWER-click (i.e. hold down the SHIFT-key while clicking with the primary mouse button (see [[Using the mouse]]) or RETURN (see [[Using the keyboard]])) on a source row in the ECB-Sources-windows then the source will not be displayed in an edit-window but it will be scanned in the background and all its contents (e.g. methods and variables) are listed in the _ECB-Methods-window_ (see [[ECB Methods-window]]) so you can get an overlook over the source without changing the buffer in the edit-window.

* Clicking on the source file with the secondary mouse button or C-RETURN (see [[Usage of ECB]]) will open the source file in another edit window - which one depends on the setting in `ecb-mouse-click-destination`.
* Right clicking on a source file (mouse-button 3) will open a popup menu where different operation on the item under the mouse cursor can be performed. This popup-menu offers operations for version-control, dired, grep, filtering the file-names and some file-operations like deleting the related file from disk. In addition the ECB-Sources-window can be maximized via the popup-menu.

**** Activating/Displaying the ECB-Sources-Window

Either use one of the predefined layouts which contain the sources ECB-window (see [[Changing the ECB-layout]]) (e.g. via `C-c . l c`) or create a new ecb-layout via the command `eco-create-new-layout` and add a buffer of type “sources” into this new layout (see [[Creating a new ECB-layout]]).

**** Customizing the ECB-Sources-Window

See [[ecb-sources]] for a list of all options currently available for customizing this ECB-window to your needs.

*** The ECB Methods-Window

The _ECB-Methods_ ECB-window contains all parsed and recognized tags of the current source-buffer. It is called “Method-buffer” because ECB is mostly designed for browsing sourcecode files and for programming-languages these tags are often methods (and variables etc.) To simplify explanations we talk in the following only about methods and variables - but in general the method-buffer can contain any kind of tags (e.g. sections and subsections for texinfo buffers).

Per default the content of the methods-ECB-window is automatically synchronized and updated with current point of the current source-buffer in the edit-area (see [[ECB-window synchronizing]]). This and other important informations about usage of the powerful Methods-window of ECB can be found in [[The Methods window]].

**** Usage of the Methods ECB-Window

* When a node (e.g. method or variable) is selected with the primary mouse button (see [[Using the mouse]]) or RETURN (see [[Using the keyboard]]) the buffer in the edit-window (which one depends on the setting in `ecb-mouse-click-destination`) will jump to the method/variable.

    IMPORTANT: If you use the POWER-click (i.e. hold down the SHIFT-key while clicking with the primary mouse button (see [[Using the mouse]]) or RETURN (see [[Using the keyboard]])) on a node in this buffer then the edit-buffer will be narrowed to the selected tag (see also option `ecb-tag-visit-post-actions`). But this works only for sources parsed by semantic, not by imenu or etags!

* Clicking on a node with the secondary mouse button or C-RETURN (see [[Usage of ECB]]) will jump to the method in another edit window - which one depends on the setting in `ecb-mouse-click-destination`.
* Right clicking on a node will open a popup menu where different operation on the item under the mouse cursor can be performed. The popup-menu offers commands for filtering the displayed tree-nodes, hiding/narrowing the related tags in the source-buffer and expanding/collapsing one/all tree-nodes according to a certain expansion-level.

**** Activating/Displaying the Methods ECB-Window

Either use one of the predefined layouts which contain the methods ECB-window (see [[Changing the ECB-layout]]) (e.g. via `C-c . l c`) or create a new ecb-layout via the command `eco-create-new-layout` and add a buffer of type “methods” into this new layout (see [[Creating a new ECB-layout]]).

**** Customizing the Methods ECB-Window

See [[ecb-methods]] for a list of all options currently available for customizing this ECB-window to your needs.
