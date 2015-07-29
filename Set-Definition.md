The Set Definition (also called as Set Def, set xml, set.xml) is an `.xml` file which defines a single set (or expansion) of the game.  It originates from the modular nature of collectible card games, where new cards are periodically released in groups referred to as "sets" or "expansions".

The Set Definition contains the raw data for the cards used in a game, including all custom properties (defined in [[definition.xml]]) of the card.  It can also define specific properties of the set itself, such as the "booster pack" information required to generate card pools for [[Limited Game]] play.

# Set XML Structure

<a href="#set">`<set>`</a>

*  <a href="#packaging">`<packaging>`</a>
*  <a href="#markers">`<markers>`</a>
*  <a href="#cards">`<cards>`</a>

`</set>`


## <a name="set">`<set>`</a>

Every set.xml file must have a root element called `set`. This contains all the child elements as well as the special properties of the set.  These are the following attributes for `set`.

* `name` - The name of the set.
* `id` - The [[GUID]] associated with the set. 
* `gameId` - The [[GUID]] of the game this set belongs to.
* `version` - The version of this set.
* `gameVersion` - The minimum version of the game definition required to use this set.


## <a name="packaging">`<packaging>`</a>
TODO

## <a name="markers">`<markers`</a>
TODO

## <a name="cards">`<cards>`</a>

Contains any number of child `<card>` elements, each one representing a single card.

### `<card>`

Contains all data assigned to a specific card in the game.  This includes all custom properties of that card (card data such as its Type, Cost, Rules Text, Collector Number, etc), as well as any "alternate" versions of that card.

The `<card>` element contains the following attributes:

* `name` - the name of the card.  This is used in various locations within OCTGN as a way to identify the card for players (deck lists, python, chat logs, deck editor, etc)
* `id` - the [[GUID]] assigned to this card.  This is the GUID that you want image files to be linked to in order to match the image to the card.
* `size` - OPTIONAL, the size identifier for the card, if you want the card to use a [[custom card size]] (TODO: Add link)

The `<card>` element can also contain any number of `<property>` and `<alternate>` child elements.

###`<property>`

Defines the value of a specific custom property for the card.  The custom properties are defined in the [`<card>`](definition.xml#card) element of [[definition.xml]]. Only one entry for each property can be defined.

Here are the required attributes for `<property>`:

* `name` - The of the property.  This name must match one of the custom properties defined in the game definition.
* `value` - The value you want to assign to the property.

You do not need to assign a value to every defined custom property.  If you choose to omit certain properties, then OCTGN will consider the missing property's value to be empty.

<a name="alternate" />
# `<alternate>`

Some cards may have "alternate" forms to them.  These are a different set of properties and images that are assigned to the same card object, which can be "swapped" back and forth in-game.  An example of this is a card with two faces, or a card which can "transform".  All alternates of a given card share the same GUID, since they are still the same card.

The attributes and child elements of `<alternate>` are the same as for `<card>`, with one exception.  Instead of the `id` attribute for the GUID, an alternate uses the `type` attribute.  This is a identifier name associated with the specific alternate, which is used by python to switch back and forth between alternates.  It is also used to match alternates to different image files, using the filename syntax `{cardGUID}.{type}.{img}`.  The `type` identifier is unique within a card, but can be used by multiple cards.  Only alphanumerical characters are allowed.

Here is an example of `<cards>` with all of its child elements:

```xml
  <cards>
    <card id="50d634aa-9aed-4583-81d6-c3097c090271" name="jim" size="Wide" >
        <property name="fruit" value="banana"/>
        <property name="stamina" value="1"/>
    </card>
    <card id="92abea24-1caa-49ee-bfbf-f696d64b20d3" name="joe">
        <property name="fruit" value="pear"/>
        <property name="stamina" value="12"/>
        <alternate name="joe apple" type="altfruit1">
            <property name="fruit" value="apple"/>
        </alternate>
        <alternate name="joe orange" type="altfruit2">
            <property name="fruit" value="orange"/>
            <property name="stamina" value="15"/>
        </alternate>
    </card>
  <cards>
```