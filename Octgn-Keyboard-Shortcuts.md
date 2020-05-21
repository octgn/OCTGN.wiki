* [Deck Editor](#deck-editor)
* [In Game](#in-game)
* [Main Window](#main-window)

# Deck Editor
Tips:
* Search Window can be sorted by clicking the headers
  * To sort by additional columns, hold <kbd>Shift</kbd> when clicking column headers. 
* Deck sections can be viewed in sorted order by clicking the toggle in the headers
  * The current mode will be displayed by the button
  * This does not reorder the deck and cards cannot be manually sorted in this view, however if a card is removed and re-added, it does not remember its position and will be placed at the end. (This includes the <kbd>Shift</kbd> + <kbd>Drag</kbd> hotkey)
* Several commands in the search tab can be executed an arbitrary number of times by typing the number before pushing the hotkey. e.g. <kbd>1</kbd> -> <kbd>0</kbd> -> <kbd>Enter</kbd> will add 10 of the selected card to the active section.

| Keys    | Description
|---------|-------------------
| <kbd>Ctrl</kbd> + <kbd>L</kbd> | Load a deck
| <kbd>Ctrl</kbd> + <kbd>N</kbd> | Create a new deck
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save deck
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Save deck as...
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>X</kbd> | Export deck as text file...
| <kbd>Ctrl</kbd> + <kbd>F4</kbd> <br/><kbd>Ctrl</kbd> + <kbd>W</kbd> | Close tab
| <kbd>F12</kbd> | Always Show Proxy
#### Deck Section
| Keys    | Description
|---------|-------------------
| [<kbd> Shift </kbd> +] <kbd>Tab</kbd> | Select the next [or previous] deck section
| <kbd>Ctrl</kbd> + <kbd>+</kbd> <br/> <kbd>Ctrl</kbd> + <kbd>Down</kbd> | Move selected card down
| <kbd>Ctrl</kbd> + <kbd>-</kbd> <br/> <kbd>Ctrl</kbd> + <kbd>Up</kbd> | Move selected card up
| <kbd>Ctrl</kbd> + <kbd>Home</kbd> | Move selected card to top
| <kbd>Ctrl</kbd> + <kbd>End</kbd> | Move selected card to bottom
|<kbd>Ctrl</kbd>+<kbd>1</kbd>-<kbd>0</kbd> | Move all of a card to section 1-10 on current tab (player/Global)
|<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>1</kbd>-<kbd>0</kbd> | Move all of a card to section 1-10 on other tab (player/Global)
| <kbd>+</kbd> <br/> <kbd>Insert</kbd> | Increase card quantity by one
| <kbd>-</kbd> <br/> <kbd>Delete</kbd> | Decrease card quantity by one
| <kbd>Enter</kbd> <br/> <kbd>Esc</kbd> | Expand or collapse selected section
|<kbd>LMouse</kbd> + <kbd>Drag</kbd> | Move a single card between sections
|<kbd>Shift</kbd> + <kbd>LMouse</kbd> + <kbd>Drag</kbd> | Move all of a card; can be used to re-order
#### Search Tab
| Keys    | Description
|---------|-------------------
| [<kbd> Shift </kbd> +] <kbd>Tab</kbd> | Select the next [or previous] deck section
| <kbd>Shift</kbd> + <kbd>G</kbd> | Move to end of search list
| [<kbd>0-9</kbd> ->] <kbd>Insert</kbd> <br/> [<kbd>0-9</kbd> ->] <kbd>+</kbd> <br/> [<kbd>0-9</kbd> ->] <kbd>A</kbd> <br/> [<kbd>0-9</kbd> ->] <kbd>I</kbd> <br/> [<kbd>0-9</kbd> ->] <kbd>Enter</kbd> | Add a[#] card(s) to selected deck section
| [<kbd>0-9</kbd> ->] <kbd>Delete</kbd> <br/> [<kbd>0-9</kbd> ->] <kbd>-</kbd> <br/> [<kbd>0-9</kbd> ->] <kbd>D</kbd> | Remove a[#] card(s) from selected deck section
| [<kbd>0-9</kbd> ->] <kbd>J</kbd> | Select one[#] card(s) down
| [<kbd>0-9</kbd> ->] <kbd>K</kbd> | Select one[#] card(s) up
| <kbd>Esc</kbd> | Clear # for above commands
# In Game

*NOTE: Game definitions should NOT bind action hotkeys to any of these shortcuts, as they cannot be overridden.
 
| Keys    | Description
|---------|-------------------
| <kbd>Spacebar</kbd> + <kbd>Left Click</kbd> + <kbd> Drag </kbd>| Moves gameboard 
| <kbd>Ctrl</kbd> + <kbd>-</kbd> | Zooms out gameboard
| <kbd>Ctrl</kbd> + <kbd>+</kbd> | Zooms in gameboard
| <kbd>F10</kbd> | Reset gameboard view
| <kbd>F11</kbd> | Full screen
| <kbd>Ctrl</kbd> + <kbd>L</kbd> | Load a deck
| <kbd>Ctrl</kbd> +  <kbd>Shift</kbd> + <kbd>L</kbd> | Start a limited game
| <kbd>Ctrl</kbd> + <kbd>Esc</kbd> | Bring up main window
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F10</kbd>| Bring up context(right-click) menu
| <kbd>Ctrl</kbd> + <kbd>T</kbd> | Focus cursor to chat box
| <kbd>Page Up</kbd> | Bring card to front
| <kbd>Page Down</kbd> | Send card to back
| <kbd>Shift</kbd> + <kbd>Left Click</kbd>| Targets a card
| <kbd>Ctrl</kbd> + <kbd>Left Click</kbd>| Adds card to current selection
| <kbd>Ctrl</kbd> + <kbd>P</kbd>| Peeks at a (facedown) card

# Main Window
| Keys    | Description
|---------|-------------------
| <kbd> Ctrl</kbd> + <kbd>F12</kbd>| Bring up the diagnostics menu