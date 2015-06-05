The Game Definition package is the plugin that provide all of the necessary data required to play a game on OCTGN.  You may see these files described with many interchangeable terms, including Game Definition, Game Plugin, and Game Package.

Game Definitions use the `.nupkg` or `.o8g` file extensions, but are simply `.ZIP` packages.  The [[o8build]] app is used to validate and compile Game Definition packages in the `.nupkg` format, which is necessary to utilize the Game Feeds functionality within OCTGN.

# Game Defintion Structure

Game Definitions must be built using the following file structure.  Additional folders may be included as specified in [[definition.xml]] Note that file and folder names should only use the characters a-z, A-Z, 0-9, and CANNOT contain spaces.

    ROOT DIRECTORY
    | definition.xml *Only file allowed in this folder
    | + Sets
        + {SetName} *One folder for each set
        | + Markers (contains optional marker images specified in set.xml) *OPTIONAL
        | + Cards (contains optional full card images specified in set.xml) *OPTIONAL
        | + Crops (contains optional cropped card images specified in set.xml) *OPTIONAL
        | set.xml *Only file allowed in this folder

Often module creators define additional folders like "groups", "counters" and "scripts" to organize the files, images, and other assets utilized by the game definition.

# Game Definition Contents

For further documentation on specific elements of the Game Definition, see:
  * [[definition.xml]]  - defines the game properties
  * [set.xml](setDefinition)  - defines the cards and/or markers contained within a set
  * [Proxy Templates](proxyGenerator)  - Used by OCTGN to generate "Proxy" images of a card if is no image installed for that card
  * [Python Scripting Language](Scripting in Python)  - The scripting language used by OCTGN to provide  advanced scripting for gameplay
