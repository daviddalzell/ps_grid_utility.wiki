This panel provides direct access to all of the core grid preferences without the need to actually launch the preferences window.  

![panel screenshot](https://1.bp.blogspot.com/-hgZlSKfsEvc/WXu1wZ7YGHI/AAAAAAAABAw/pEIguM-SOaIkw6DmeOPOyLn84z-2076mwCLcBGAs/s1600/7-28-2017%2B3-06-30%2BPM.jpg)

Features:
* Grid updates on change, so you can see what you are doing while you do it.
* Grid Spacing slider can be set to snap to powers of two. This can be toggled using the checkbox at bottom of the panel(defaults to on).
* Color preset buttons for fast color switching, or select your own custom color.

Usage:
* This extension is not packaged to run as a built-in extension in Photoshop CC 2019, but it can be run in debug mode. To run as debug, you must edit `HKEY_CURRENT_USER\SOFTWARE\Adobe\CSXS.9` by adding or setting `PlayerDebugMode` to `1`.  There is a .REG file included that will set this key for CC 2019.  For other versions of CC, replace the CEP version 'CSXS.9' with corresponding CEP version number.  For example, for CC 2018, the CEP version is 8.
* The extension scripts need to be placed in a directory within `C:\Program Files (x86)\Common Files\Adobe\CEP\extensions`.

Known issues / todo:
1. sometimes the grid stops updating or gets very laggy --- toggling show grid off/on usually fixes this issue
2. currently user changes are not saved in CC preferences, so they are lost between sessions.


