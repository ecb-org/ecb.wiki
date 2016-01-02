# All ECB-Windows of ECB

ECB displays a number of informational windows that allow for easy source code navigation and overview. These informational windows are called _ECB-Windows_. Each ECB-window is displayed in its own special window/buffer which is dedicated and read-only.

There are some “basic” ECB-windows (e.g. for browsing directories and sources) and some “add-on” ECB-windows for special purposes like displaying the definition of the current symbol under point. This chapter describes all ECB-windows of ECB in detail.

In the following subsections these basic ECB-windows of ECB will be explained in detail.

* [[Tree-buffer basics]]: General introduction into tree-buffers
* [[Tree-buffer styles]]: Displaying the trees with different styles
* [[ECB Directories-window]]: Contents of the ECB Directories-window
* [[ECB Sources-window]]: Contents of the ECB Sources-window
* [[ECB Methods-window]]: Contents of the ECB Methods-window
* [[ECB History-window]]: Contents of the ECB History-window

## The basic ECB-Windows of ECB

ECB offers basic ECB-windows for browsing directory-structures, files of a directory and contents of source-files (e.g. methods and variables). These basic ECB-windows are build from a special class of ECB-windows, called tree-buffer. See [[Tree-buffer basics]] for more details about the functionality of tree-buffers. See [[Tree-buffer styles]] to get an impression about the look & feel of these tree-buffers.

In the following subsections these basic ECB-windows of ECB will be explained in detail.

### General Introduction into Tree-Buffers

#### Content and Structure of a Tree-Buffer

ECB displays most of its informations (e.g. about directory-structures or file-contents) in so called _tree-buffers_ which means the display of such a tree-buffer is structured in a tree consisting of _tree-nodes_. Every line in a tree-buffer displays exactly one tree-node. Each node can have any arbitrary number of _children-nodes_. If a tree-node has no children then it is called a _leaf_.

Each tree-buffer of ECB is displayed in an own special ECB-window/buffer which is read-only ie. not editable.

The difference between a natural tree like a fir and an ECB-tree is that the root(-node) of a tree-buffer is not visible but only its children. In the example below the nodes parent-node-1 and parent-node-2 are the children of the invisible root-node.

If a tree-node contains at least one child it is displayed with a special expand/collapse-symbol (see the example below). This symbol allows expanding (rsp. collapsing) the tree-node wheras expanding means to display the children-nodes and collapsing means to hide the childrens of a tree-node.

Here is an example of a tree-buffer:

    [+] parent-node-1  -------.
    [-] parent-node-2  -------|
        [-] expanded  --------|
            leaf-node-1  -----|
            leaf-node-2  -----|-----[tree-nodes]
            leaf-node-3  -----|
            leaf-node-4  -----|
        [+] collapsed  -------´
         |
         `-----------------[expand/collapse-symbol]

#### Possible Actions for a Tree-Node

In most cases an action is triggered when clicking with the mouse onto a tree-node (e.g. clicking onto “leaf-node-1” or “parent-node-1” in the example above). Which actions depends on the type of the tree-buffer. For example clicking on a tree-node in the ECB-sources-buffer (which is the name of a source-file) opens the relelated file in the edit-area of ECB (see [[ECB Sources-window]]) whereas clicking onto a node in the ECB-methods-buffer (which is the name of a tag in the current source-file displayed in the edit-area) “jumps” to the location of this tag in the source-buffer in the edit-area (see [[ECB Methods-window]]).

Almost every ECB-window of ECB offers a special popup-menu when clicking with the right mouse-button (of course also possible via keyboard, see [[Using the keyboard]]) onto a tree-node (e.g. some senseful actions possible for directory-nodes like grepping this directory or performing version-control actions for this directory or something else).

See ECB [[Directories-window]], [[ECB Sources-window]], [[ECB Methods-window]] and [[Add-on ECB-windows]] for a detailed description which actions are triggered and which popup-menus are offered in all the ECB-windows of ECB.

#### Sticky Parent-Node for Tree-Buffers

In the header-line (only for GNU Emacs) of a tree-buffer always the current-parent node of the first visible node is displayed (if there is a parent node). So a user always has a good overview to which parent a node belongs. This sticky node is exactly in the same manner clickable as all other nodes (see above).

There is a option `ecb-tree-make-parent-node-sticky` which enabales/disables this feature (default is enabled).

There is also an option `ecb-tree-stickynode-indent-string`. Normally there is no need to bother with this option but if you encounter alignment-problems with the sticky node in the headerline then take a look at this option, because it allows to fix the problem.

This feature is only available for GNU Emacs >= 21.

### Displaying the Trees With Different Styles

ECB offers three different styles for the tree-buffers in the ECB-windows. Two of the styles are ascii-based and one style uses images for drawing the tree-structure.

#### Basic Knowledge About The Styles

There are nine image-names which define the control- and guide-symbols to draw the tree. Here is the list of the allowed image-names and the related corresponding ascii-symbols:

* open (“`[-]`”): The control-symbol displayed for an opened tree-node which has several subnodes. Clicking onto this control closes the node.
* close (“`[+]`”): The control-symbol displayed for a closed tree-node, i.e. an expandable node with subnodes but all subnodes are hidden. Clicking onto this control opened the node and displays its subnodes - if there are any. If it has no subnodes the empty-symbol will be displayed.
* empty (“`[x]`”): The symbol displayed for an empty node. An empty node is a node which could have subnodes but has currently none.
* leaf (“`*`”): The symbol displayed for a node which can not have any subnodes so it is a “leaf” in the tree.
* guide (“`|`”): The symbol used for drawing vertical “guide-lines” for opened nodes. See the example below.
* no-guide (“` `”): Sometimes invisible guide-lines are needed to draw the tree.
* end-guide (“`”): The symbol used for the guide-line of the last subnode of an opened node.
* handle (“`-`”): The symbol displayed before every subnode. Each handle is connected to a guide-line - either a normal guide or an end-guide.
* no-handle (“` `”): An invisible handle.

A tree will be build-up with these elements like follows:

    [-] node-with-subnodes      (open)
     |-[+] not-empty-subnode1   (guide+handle+close)
     |-[x] empty-subnode        (guide+handle+empty)
     `-[-] not-empty-subnode2   (end-guide+handle+open)
        |-* leaf-1              (no-guide+no-handle+guide+handle+leaf)
        `-* leaf-2              (no-guide+no-handle+end-guide+handle+leaf)

#### How To Customize the ASCII-Styles

The ECB-option `eco-tree-buffer-style` offers two different styles completely drawn with ascii-controls and -guides.

Ascii-style with guide-lines (value `ascii-guides`) [1]:

    [-] ECB
     |  [+] code-save
     `- [-] ecb-images
         |  [-] directories
         |   |  [-] height-15
         |   |   |  * close.xpm
         |   |   |  * empty.xpm
         |   |   |  * leaf.xpm
         |   |   `- * open.xpm
         |   |  [+] height-17
         |   |  [+] height-19
         |   `- [+] height-21
         |  [x] history
         |  [x] methods
         `- [x] sources

Ascii-style without guide-lines (value `ascii-no-guides`) - this is the style used by ECB <= 1.96:

    [-] ECB
        [+] code-save
        [-] ecb-images
            [-] directories
                [-] height-15
                    * close.xpm
                    * empty.xpm
                    * leaf.xpm
                    * open.xpm
                [+] height-17
                [+] height-19
                [+] height-21
            [x] history
            [x] methods
            [x] sources

The tree-layout of both ascii-styles can be affected with the options `eco-tree-indent` and `ecb-tree-expand-symbol-before` (the examples above have set 4 for the former and true for the latter one). For the guide-style the face and color of the guide- and handle-symbols can be customized with the option `ecb-tree-guide-line-face` (default is the equal-named face).

Footnotes
---
[1] For a better look&feel of such a tree-buffer ECB displays only the last subnode of an opened node with a handle!

#### Which Images Are Used For The Tree

Depending on the value of `eco-tree-buffer-style` and the image-support of Emacs, the tree-buffer try to use images instead of strings to draw a nice-looking tree.

If images can and should be used then the option `ecb-tree-image-icons-directories` tells ECB where to search for suitable image-icons for each of the nine image-names (see above). An image is used for displaying a control with name “XXX” if one of the directories of `ecb-tree-image-icons-directories` contains an image-file with basename “ecb-XXX” and an extension which is supported by Emacs. Currently supported extensions are “.xpm”, “.png”, “.gif”, “.jpeg”, .”jpg” and “.xbm”.

Example: To display the control with name “open” with a suitable image then one of the directories of `ecb-tree-image-icons-directories` must contain a file with name “ecb-open.xpm” or “ecb-open.png” etc. See the description of this option to get all important details how and in which sequence ECB searches the directories of `ecb-tree-image-icons-directories`.

ECB comes with predefined default-images usable for every tree-buffer and special images for the Directories- and the Methods-tree-buffer. They are defined in several different heights - so for the most senseful font-heights of a tree-buffer a fitting image-size should be available. The shipped images reside either in the subdirectory "ecb-images" of the ECB-installation or - if ECB is installed as regular XEmacs-package - in the ECB-etc data-directory (the directory returned by evaluating (locate-data-directory "ecb"). If you do not want to change the images then you normally have nothing to do because the default value of `ecb-tree-image-icons-directories` points already to the correct image-directories.

A special remark for XEmacs:

At least XEmacs 21.14 (but probably previous versions too) has a bug in its display-engine which prevents adjacent images to be displayed correctly. The effect is, that in a row of two or more adjacent images (e.g. end-guide+handle+open - see the tree-example above) always all images are masked by the last one, means only the last one is visible. If at least one normal character (e.g. a space) is placed between two images then the images are displayed correctly. Therefore ECB has implemented the following work-around to get best possible results with XEmacs: open-, close-, empty-, leaf-, guide-, end-guide- and no-guide-images are displayed with images and the handle- and the no-handle-images are displayed with the corresponding ascii-symbols (which is “-” rsp. “ ”). The face (the color) of the handle-symbol is customizable via the option ecb-tree-guide-line-face.

This bug is already reported to the XEmacs-team. If your XEmacs has fixed this bug then add the following to your .emacs-file (or whereever your emacs-setup is located):

    (setq tree-buffer-enable-xemacs-image-bug-hack nil)

Then ECB uses images without any special work-around with XEmacs too. Just try it - if the tree-buffers look ugly then the XEmacs-bug is probably not fixed correctly.

#### Special Images for the Methods-Buffer

ECB can display all the semantic-tags in the Method-buffer with special icons for methods, variables and classes - each of them with a different icon dependend of the protection of the tag. This feature can be disabled/enabled via the option `ecb-display-image-icons-for-semantic-tags`. All the special images are located in that directory where the option `ecb-tree-image-icons-directories` point to for methods.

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
