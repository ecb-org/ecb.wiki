ECB is a global minor-mode which offers a couple of ECB-windows for browsing your sources comfortable with the mouse and the keyboard.

ECB offers some basic ECB-windows to browse your sources:

* ECB-Directories for browsing directories
* ECB-Sources for browsing source-files
* ECB-Methods for browsing the contents of a source
* ECB-History for a history for open or recently opened files

See [[Basic ECB-windows|Basic-ECB-windows]] for a detailed description what these basic [[ECB-windows|ECB-windows]] offer. See ECB-windows for a general introduction in the ECB-window-concept of ECB.

In addition ECB offers some add-on ECB-window for special purposes:

* ECB-Analyse for some intellisense stuff like possible completions or local variables
* ECB-Symboldef for displaying the documentation of current symbol under point

See Add-on [[ECB-windows|ECB-windows]] for a detailled description what these add-on ECB-windows offer.

In addition to these “special” ECB-windows you have always an edit-area where you can edit your source-files. The edit-area can be divided into several _edit-windows_ - as many as you need (see The [[edit-area|edit-area]]). And at the bottom of the ECB-frame a persistent _compilation-window_ (also called _compile-window_) can be displayed (optional), where all the output of Emacs-compilation (compile, grep etc.) and Emacs temp-buffers (help etc.) is shown (see [[Temp and compile-buffers|Temp-and-compile-buffers]]).

The following “screenshot” illustrates the typical layout of the ECB-frame [1]:

    ------------------------------------------------------------------
    |              |                                                 |
    |  Directories |                                                 |
    |              |                                                 |
    |--------------|                                                 |
    |              |                                                 |
    |  Sources     |                                                 |
    |              |                                                 |
    |--------------|                   Edit-area                     |
    |              |   (can be splitted in several edit-windows)     |
    |  Methods     |                                                 |
    |              |                                                 |
    |--------------|                                                 |
    |              |                                                 |
    |  History     |                                                 |
    |              |                                                 |
    ------------------------------------------------------------------
    |                                                                |
    |            Persistent Compilation-window (optional)            |
    |                                                                |
    ------------------------------------------------------------------

Footnotes

[1] This is only one example of the layouts ECB offers, see Changing the [[ECB-layout|ECB-layout]]
