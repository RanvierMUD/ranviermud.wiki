#Building

Here's a quick intro in how to build areas, npcs and their respective scripts.

## Directory Structure

    entities/    - All the stuff that you need to change while building
        areas/   - Area/room files
        npcs/    - Mob files
        objects/ - Any items in the game
    scripts/
        rooms/
        npcs/
        objects/
        behaviors/
            objects/
            rooms/
            npcs/

## Areas

Areas, unlike mobs and objects have 2 parts: the manifest, and the rooms. Each area is defined by a directory living under entities/areas/ containing a manifest and one or more room files.

Example:

    entities/
        areas/
            newbie_academy/
                manifest.yml
                floor1.yml
                floor2.yml

Having multiple rooms files is completely optional and only serves to help you logically separate out rooms. You could shove them all in one rooms.yml file if you like.

### The Manifest

The manifest describes the area, currently it only has two attributes: the title, and the suggested level range.

Example:

    test:
      title: 'Test Area'
      suggested_range: '1-99'

The key (test:) must be unique across all areas.

### Rooms
As mentioned above having multiple rooms files is optional, however each room file will follow the following structure:

    -
      title: 'Test'
      location: 1
      description: "You are in the test room. there isn't much here"
      script: "1.js"
      exits:
        -
          location: 2
          direction: 'north'
        -
          location: 3
          direction: 'ladder'
          leave_message:
            en: ' climbs up the ladder.'
            es: ' climbs up the ladder. ES'

Each room is an entry in the array of rooms (as noted by the -, take a look at a YML reference for more detai ls.) It then consists of the required fields title, description, location, and the optional fields script and  exits. Title and description are self explanatory except for localization (See Localization section of the w iki.) Location you can think of as the vnum, this must be unique across all rooms. See the scripting section  for more details, but suffice it to say this is going to be a filename of a file living in scripts/rooms/.


Exits is an array inside of the room each entry describing an exit. Each consists of a location and direction  (both required) and an option leave_message. The location is where the player is taken when they go in taht  direction, direction is the name AKA what the player types to walk that way. Leave message is a localized str ing (again, see the Localization section of the wiki) that is sent to all players in the room when a player l eaves. Think of it like a bamfout for the player headed that direction. While the exits definition is optiona l the player won't really be able to go anywhere if you don't give one.

## Mobiles

Mob definitions are very similar to room definitions aside from some different keys. Here is an example mob:

    -
      vnum: 1
      room: 2
      script: '1.js'
      keywords:
        en: ['guard', 'guardsman']
        es: ['guardia', 'defensor']
      short_description:
        en: 'A cityguard keeps watch, standing stoically.'
        es: 'Un guardia vigila, de pie estoicamente.'
      description:
        en: 'Dressed in militia regalia, the weathered guard eyes you carefully.'
        es: 'ES-Dressed in militia regalia, the weathered guard eyes you carefully.'

There are 3 required keys: keywords, short_description, and vnum. Vnum is, like the room, the vnum; it must b e unique across all mobs. Keywords is a list of keywords the mob can be identified by, due to localization pl ayers in different locales can use different keywords. `short_description` is what is shown to players when t hey `look` in a room but not directly at the mob. `description` is the long description and is seen when a pl ayer looks directly at the mob. `script` is exactly like for rooms except the file will live in scripts/npcs/ . `room` is the room location that the mob is standing in.

## Objects

Objects are slightly unique in that it is completely fine to have multiple copies of the same item. Aside fro m that they are almost identical to npcs. Here is an example item file named 1-sword.yml:

     - &longsword
         vnum: 1
         short_description:
             en: "a longsword"
             es: "A rapier"
         keywords:
             en: [ "longsword", "sword", "long" ]
             es: [ "rapier", "sword" ]
         description:
             en: "A fairly plain, although sharp, steel longsword."
             es: "Curved. Sword."
         room: 1
         behaviors: "wieldable"
     - *longsword

Now, there is some YML voodoo going on here so let's explain that. The - starts another array entry just like npcs except that there's `&longsword` after it, this defines an anchor or alias which we can use to refer ba ck to it later. So here we define a longsword, then make a copy of it so two longswords will exist in the same room but will be treated separately (each item can be picked up separately/etc.) The keys not shown here ar e `is_npc_held`, `inventory`, and `container`. If you want this item to load in an mob's inventory you would  add two lines: `is_npc_held: true`, and `inventory: mob-vnum-here`. You don't need to define a type for items because it can all be handled by listeners or other handlers. Example: `look in item`, would simply check if any other items have `container` set to this items uuid (see the scripting section.) or `wield item` would be a listener which returns a boolean whether or not the item can be wielded and also do anything else you want, sa y send the player a message or activate an affect, etc. See also `behaviors` in the scripting guide.

## Scripting
As mentioned all scripts are set by adding a script: filename to the definition. The filename is assumed to be in the respective directory (rooms, npcs, objects.) Here is an example script for a mob:

    exports.listeners = {
        playerEnter: function (l10n)
        {
            return function (room, player)
            {
                var rand = Math.floor(Math.random() * 5 + 1);
                if (rand === 3) {
                    player.sayL10n(l10n, 'PLAYER_ENTER');
                }
            }
        }
    };

Every script is essentially a NodeJS module. You define exports.listeners as an object with a bunch of closures corresponding to an event. Here we have an event defined for `playerEnter`. So every time a player enters the room in which this mob is standing there is a 1 in 5 chance of it greeting the player. The listeners are closures due to localization (Again, see the Localization section of the wiki.) Each listener will have its own arguments which is defined by the arguments passed to `emit('eventName', ...)`. A general rule of thumb is this: For npcs pass the room it's in and the player that's triggering the event but it could be anything you like.

Every script follows this format, for a list of events see the Events section of the wiki.

## Hotbooting your changes
Hotbooting is fully supported so there are two ways: Either simply wait until the next respawn in which case all of the changes you've made since the last respawn will be loaded in and replace the previous stuff. If you need to make major changes and don't want to risk leaving players in limbo take the server down first. The second way is by using the server hotboot command which works just like the restart command:

    hotboot [warn] [seconds to hotboot]

If warn is given it will warn all players immediately then after 3/4 of the time has passed (Example: `hotboot warn 20` will warn immediately then when there is 5 seconds left)
