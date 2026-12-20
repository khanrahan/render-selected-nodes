# Render Selected Nodes

Plugin for [Autodesk Flame software](http://www.autodesk.com/products/flame).

Render selected Render or Write File nodes.  You might find this faster than using the Render List menu inside Batch.

## Compatibility
|Script Version|Flame Version|
|---|---|
|v1.X.X|Flame 2025 and newer|

## Installation
Download the latest release from [Github](https://github.com/khanrahan/render-selected-nodes/releases).

Extract the zip and copy the `render-selected-nodes-#.#.#/` folder to the appropriate location below:

### Flame 2025 and newer
To make available to all users on the workstation, copy the folder to `/opt/Autodesk/shared/python/`

For specific users, copy the folder to the appropriate path below...
|Platform|Path|
|---|---|
|Linux|`/home/<user_name>/flame/python/`|
|Mac|`/Users/<user_name>/Library/Preferences/Autodesk/flame/python/`|

**Upgrading from an earlier release?** Delete the old single `render_selected_nodes.py` from your python folder first.  Otherwise Flame loads both copies and the menu item shows up twice.

### Last Step
Finally, inside of Flame, go to Flame (fish) menu `>` Python `>` Rescan Python Hooks

## Menus
- Right-click selected nodes in the Batch schematic `>` Render... `>` Selected Nodes

## Acknowledgements
Many thanks to [pyflame.com](http://www.pyflame.com)
