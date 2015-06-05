This is the only file found in the root directory of the [[Game Definition]].  It is an XML file which contains all of the data and properties that OCTGN requires to locate the game on a feed, play the game, or use the deck editor.  This page outlines and documents the structure of the XML.

NOTE: ALL files, images, and other assets used by the game definition must be placed in folders, as only the only file allowed in the root directory is this XML (definition.xml).  When defining the source URL links to these files, use the _relative path_ from the root directory.  For example, if you have a Python file called `scripts.py` in the `Scripts` folder, use `Scripts/scripts.py` as the src. (Case-sensitive, note that there is no slash at the beginning of the URL)

## XML Structure

[[o8build]] requires the child elements of ``<game>``  to be in a _specific order_ as listed below.  Child elements that are mandatory will have a * denoting so.


<a href="#game">`<game>`</a>*
*  <a href="#scripts">`<scripts>`</a>
*  <a href="#events">`<events>`</a>
*  <a href="#sounds">`<sounds>`</a>
*  <a href="#fonts">`<fonts>`</a>
*  <a href="#proxygen">`<proxygen>`</a>
*  <a href="#documents">`<documents>`</a>
*  <a href="#gamemodes">`<gameModes>`</a>
*  <a href="#globalvariables">`<globalvariables>`</a>
*  <a href="#card">`<card>`</a>*
*  <a href="#table">`<table>`</a>*
*  <a href="#player">`<player>`</a>*
*  <a href="#shared">`<shared>`</a>
*  <a href="#deck">`<deck>`</a>
*  <a href="#shareddeck">`<sharedDeck>`</a>

``</game>``

## <a name="game">`<game>`</a>

Every game must have a root xml element called `game`. These are the following attributes for `game`.
* `name` - This is the name of your game
* `id` - This is a [GUID](http://www.guidgenerator.com/) used to uniquely identify this game. Every game must have a unique GUID.
* `octgnVersion` - This is the minimum version of OCTGN that your game is compatible with.  You must use OCTGN's 4 digit versioning system, i.e. `3.1.70.0`
* `version` - This is the version of your game.  You must use the 4 digit versioning system, i.e. `3.1.70.0`.  OCTGN will always install/update the largest game version it can find within its installed feeds.  It is recommended that you increase the version number every time you put out a new release, otherwise some players may not receive the update. Note that players will not be able to play together if their game's versions differ by the first two digits.
* `scriptVersion` - This is the specific version of the Python API version that your game scripts will use. You can see [which versions are available here](https://github.com/octgn/OCTGN/blob/master/octgnFX/Octgn/Scripting/ApiVersions.xml) and [which events each version supports here](https://github.com/octgn/OCTGN/blob/master/octgnFX/Octgn.Library/Scripting/GameEvents.xml). If the version number you use does not exist (for example, if that version has expired from OCTGN), OCTGN will default to the oldest version available.
* `markersize` - The height value that markers will size to on cards.  The value is the same unit as the defined height of the card, and all marker images will resize to the same height value.
* `setsurl` - This is a URL where users can go to find available [image packages](Card package) for the game. It is not currently used by OCTGN.
* `gameurl` - This is the main URL for your game, and will appear in the game' information panel in the game feeds.  It provides a useful link for the user to find more information online about the game.  It is also the link that OCTGN will provide the user if there is an error with the game definition.
* `authors` - This is a comma separated list of authors of a game, for example `Joe, Jim`.  It is displayed in the information panel on the game feed.
* `description` - This is a short description of your game that appears in the information panel on the game feed. This will give users a taste of what your game is about before they download it.
* `tags` - This is a space separated list of searchable tags that will help users find your game.  It currently has no functionality in OCTGN.
* `iconurl` - This is a URL to an image file on the internet, to be displayed as the game icon in the game feeds.  OCTGN fits the icon into a 64x64 space, so a square-shaped image is recommended.
* `usetwosidedtable` - **Optional**, defaults to True.  This sets the default setting for whether or not the table will be two-sided.  Users can change this value while in the pre-game lobby.
* `noteBackgroundColor` - **Optional** - Sets the background color for notes. Uses hex values, with the first value pair being the transparency value. Ex. #AAFF0000 . Solid red background that's not completely opaque.
* `noteForegroundColor` - **Optional** - Sets the foreground color for notes. Uses hex values, with the first value pair being the transparency value. Ex. #AAFF0000 . Solid red background that's not completely opaque.

##  1. <a name="scripts">`<scripts>`</a>

Defines any Python scripting files used by the game. See [Scripting in Python](scripting in python) for more information on the Python scripting engine.

Each script file has its own ``<script>`` tag, and contains the following attributes: 

* `src` (The relative path of the script file)

An example of the ``<scripts>`` tag:
```XML
<scripts>
    <script src="Scripts/scripts.py"/>
    <script src="Scripts/actions.py"/>
</scripts>
```

## 2. <a name="events">`<events>`</a>

OCTGN can call specific Python script functions when certain in-game events are triggered, such as a player ending their turn, loading a deck, restarting the game, or moving a card.  This allows a game's Python scripting to provide customized functionality to in-game events.

The events are associated with a specific Python API version, as declared in the `<game>`'s `scriptVersion`.  The events may behave differently depending on the API version.

Each game event may pass specific parameters, such as the card objects, player triggering the event, or various properties of the card, to the assigned python function.  It is important that your python function includes the correct parameters for the given event, otherwise you will receive errors.  To view a list of all the available events for a given API version, as well as the required parameters, <a href="https://github.com/octgn/OCTGN/blob/master/octgnFX/Octgn.Library/Scripting/GameEvents.xml">CLICK HERE.</a>

Each event has its own ``<event>`` tag, and contains the following attributes: 

* `name` (The exact name of the event to be triggered)
* `action` (The name of the Python function to pass the event's parameters to)

NOTE: You may use the same event more than once, if you wish to pass the parameters to more than one python function.

Here's a practical example of implementing an `OnChangeCounter` event into a game:

```xml
<events>
    <event name="OnMoveCards" action="moveCardEvent"/>
    <event name="OnMoveCards" action="anotherMoveCardEvent"/>
    <event name="OnChangeCounter" action="counterChangeEvent"/>`
</events>
```

This is what the parameters for the OnChangeCounter event looks like (from <a href="https://github.com/octgn/OCTGN/blob/master/octgnFX/Octgn.Library/Scripting/GameEvents.xml">Game Events Reference</a>):

```xml
<event name="OnChangeCounter">
    <param name="player" type="Player"/>
    <param name="counter" type="Counter"/>
    <param name="oldValue" type="int"/>
</event>
```

When the event is triggered, OCTGN will will pass the (player, counter, oldValue) parameters to the `counterChangeEvent` function defined in your Python script file(s):

```python
def counterChangeEvent(player,counter,oldValue):
    notify("{} changes {} counter from {} to {}".format(player,counter,oldValue,counter.value))
```

## 3. <a name="sounds">`<sounds>`</a>

Defines sound files which are available to use in-game via the [playSound() python API function](https://github.com/octgn/OCTGN/wiki/OCTGN%20python%20api%20reference#playsound) (only subscribers can hear sounds). 

The supported sound files are `.wav`, `.mp3` or `.ogg`.

XML example:

```XML
<sounds>
    <sound name="doorbell" src="Sounds/doorbell.wav"/>
</sounds>
```

##  4. <a name="fonts">`<fonts>`</a>
You can include multiple fonts in your game definition, which some games have used to include game-specific symbols or styles to their games.  The fonts must be included in the game definition, so you cannot reference fonts which may be installed on the user's computer.  Only TrueType fonts, `.ttf` are allowed.

The following attributes are used in the `<font>` tags:

* src (the relative path to the font file)
* size (the size of the font to display)
* target (the area within OCTGN to apply the font to)

There are four areas within OCTGN that you can apply custom fonts to, as specified by the `target` attribute (Note that each `target` can only be assigned once):

 * `context` (the input section of the in-game chat box)
 * `chat` (the logged chat messages in the in-game chat box)
 * `notes` (the game notes functionality)
 * `deckeditor` (the text displayed within the deck editor's card database

```xml
  <fonts>
    <font src="fonts/Western-Regular.ttf" size="11" target="context" />
    <font src="fonts/Western-Regular.ttf" size="11" target="chat" />
    <font src="fonts/Western-Regular.ttf" size="11" target="notes"/>
    <font src="fonts/Western-Regular.ttf" size="11" target="deckeditor" />
  </fonts>
```

##  5. <a name="proxygen">`<proxygen>`</a>
Defines the location of the proxy template XML definition. See See [proxy Generator] (proxyGenerator) for more detailed explanation of this functionality.

The following attributes are used:

* `definitionsrc` (the relative path of the proxy template XML definition)

NOTE: the `definitionsrc` attribute is within the `<proxygen>` tag; there are no child elements.

##  6. <a name="documents">`<documents>`</a>
The Game Definition can define plain text or html documents to serve various functions in-game, such as "Game Rulebook" and/or "Game Help".  These are specialized buttons that appears under the "Help" tab of the in-game ribbon.

For each button, you MUST define the label name, icon image, and source path.  The XML tags look like this:

```xml
    <documents>
        <document name="{Label}" icon="icon/mypic.jpg" src="documents/thedoc.txt" />
        <document name="document name2" icon="icon/mypic2.jpg" src="documents/thedoc2.txt" />
    </documents> 
```

Documents will appear in a window width of 800px.

If you use HTML documents, you can do any complex function that HTML supports, for example hyperlinking or redirecting. You can even use it to include images in your documentation.

The icon won't appear, but it's still required (see [#876](https://github.com/octgn/OCTGN/issues/876)

##  7. <a name="gamemodes">`<gameModes>`</a>

The `gameModes` tag lists the different `gameMode`'s available for your game.

###gameMode
* name (The name of the game mode. Can be anything you want. (ex: Texas Holdem, Go Fish, Blackjack)
* shortDescription (A short description of the game mode. Lets the user know what it means.)
* image (Relative path to an image for the game mode.)
* playerCount (The number of players required to start the game. Can be less/more in custom, but must be exact in matchmaking)

##  8. <a name="globalvariables">`<globalvariables>`</a>

OCTGN maintains its own type of Global Variables, which are truly global as all players are able to read and write them.  This differs from Python's own Global Variable system, which are only stored locally and do not broadcast to other players.

This is used to assign initial conditions to the global variables are readable and writable by all players.  The variables are referenced in globalvariable tags, and are written as such:

```XML
<globalvariables>
    <globalvariable name="dealer" value="1" /> 
</globalvariables>
```

in Python, use [```getGlobalVariable(name)](OCTGN python api reference#getGlobalVariable) to retrieve a global variable, and [```setGlobalVariable(name, value)](OCTGN python api reference#setGlobalVariable) to store one.  All players are able to read and write to the OCTGN global variables, so be wary of this while designing more complicated Python scripts using Global Variables.

Global Variables will all reset to their default values when a game is restarted.

NOTE: The global variables are always stored as a string, and must be converted via python if you wish to treat them as another variable type such as a dictionary.  Use ```str(variable)``` to convert to a string, then eval(string) to convert back to the original type.

##  9. <a name="card">`<card>`</a>


```xml
  <card back="cards/back.jpg" front="cards/front.jpg" width="63" height="88" cornerRadius="2">
    <property name="Cost" type="String" />
    <property name="Type" type="String" textKind="Tokens" />
    <property name="Rarity" type="String" ignoreText="True" textKind="Enum" />
    <property name="Number" type="Integer" />
	<size name="Wide Card" width="126" height="88" back="cards/backwide.jpg" front="cards/frontwide.jpg" cornerRadius="14"/>
  </card>
```


The `<card>` tag defines the appearance and content fields of the game cards. The following attributes are available:

| Attribute | Description | Accepted Values
| --- | --- | ---
| width | The width in mm of the card | any **INTEGER** value
| height | The height in mm of the cad |any **INTEGER** value
| front | the image resource for the unloaded front of the card | root filepath to the image
| back | the image resource for the back of the card | root filepath to the image
| cornerRadius | The rounded corners radius of the card, in mm. Optional and defaults to 0 - square corners | any **INTEGER** value

`<card>` also includes the `<property>` and `<size>` child tags:

### `<property>`

Each custom card property used in the set definitions require a `<property>` tag to define them.  The following attributes, which contain information like _cost to play_, _rules_, _rarity_, or anything else the game needs, are defined by tags.

IMPORTANT: These property names are reserved in OCTGN for specific usage, and cannot be used as a custom property name: **name**, **set**, **id**, **size**.

| Attribute | Description | Accepted Values
| --- | --- | ---
| name | The name of the property, i.e. "Cost", "Rules" | any **String** value; a-z A-Z 0-9 - _
| type | The datatype of the property | "String" , "Integer"
| ignoreText | Boolean; if True the property is hidden from python searches | "True" , "False" (default)
| textKind | Defines how string properties are sorted in the Sealed deck editor | "Free" (default), "Tokens", "Enum"
| hidden | Boolean; if True the property column is hidden from the deck editor | "True", "False" (default)

NOTES: 
* ignoreText will only hide String properties from python functions such as askCard() textKind="Tokens"

* textKind="Free" is any text, and will not appear as a filter in the sealed deck editor.
* textKind="Tokens" means that the property contains space-separated values (e.g. card type may be "Human Warrior", or color may be "Blue Yellow").  Each individual value will be its own searchable item.
* textKind="Enum" means the string is a restricted set of possible values (e.g. rarity is "Rare", "Common" or "Uncommon").  The whole string will be a searchable item.

### `<size>`

Defines all custom card sizes used by the game, which allows your cards to be different sizes in a game.  The attributes are similar to those in the `<card>` tag

| Attribute | Description | Accepted Values
| --- | --- | ---
| name | the name identifier used to flag cards with this custom size | any **STRING** value; a-z A-Z 0-9 - _
| width | The width in mm of the card | any **INTEGER** value
| height | The height in mm of the cad |any **INTEGER** value
| front | the image resource for the unloaded front of the card | root filepath to the image
| back | the image resource for the back of the card | root filepath to the image
| cornerRadius | The rounded corners radius of the card, in mm. Optional and defaults to 0 - square corners | any **INTEGER** value




##  10. <a name="table">`<table>`</a>

The table tag defines the characteristics of the virtual card table and the actions that are available from it. The following attributes are available:

* visibility (The default visibility of cards in this group. Usually "undefined")
* ordered (True if the order of the cards in the group is important, false otherwise.)
* width (The width of the group in mm.)
* height (The height of the group in mm.)
* hidden (When true, this property should never be displayed to the user. Isn't 100% working right now, e.g. it still appears in the deck builder.)

Defining the Group and Card actions is explained in the [Action Definition](Action-Definition) article.

##  11. <a name="player">`<player>`</a>

The tag defines the Hand, Counters, player-specific Global Variables and Groups available to each individual player. 
For details on Counter definitions, consult the [Counter Definition](Counter-Definition)article.

The player specific Global Variables are used to set initial values to the player's personal set of global variables.  These are writable only by the player but are still readable to other players.  They are defined as such:

```XML
<globalvariable name="standing" value="1" /> 
```

The details on the Hand and Group definitions are explained in the [Group Definition](Group-Definition) article.
It also accepts the following attribute:

* summary which describes the key indicators displayed inside the player tabs. Text is free, but {#name} placeholders are replaced by either the card count or the counter value of the corresponding object. E.g. {#Score}/{#Hand} may display 5/2 meaning a score of 5 and a hand count of 2 (if the Score counter and the Hand group are defined).

##  12. <a name="shared">`<shared>`</a>

The &lt;shared&gt; tag defines common elements all players share among each other. It contains [Counter Definition](Counter-Definition) and [Group Definition](Group-Definition).

##  13. <a name="deck">`<deck>`</a>

The <deck> tag defines the deck format. It consists of one or more &lt;section&gt; child-tags that structure the deck into multiple parts like "Main Deck" and "Side Deck". The &lt;section&gt; tags require the following attributes:

* name (The name of the deck section.)
* group (The name of the group into which the sections should be moved when a deck is loaded.)

##  14. <a name="shareddeck">`<sharedDeck>`</a>

The &lt;sharedDeck&gt; tag uses exactly the same format as the &lt;deck&gt; tag.