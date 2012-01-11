There are two types of scripting: entity scripting, and behavior scripting. While very similar there are some caveats that will be address as you read on. But first let's look at the directory structures.

## Directory Structures

    scripts/
      rooms/
      npcs/
      objects/
      behaviors/
        objects/
        rooms/
        npcs/
    l10n/
      scripts/
        rooms/
        npcs/
        objects/
        behaviors/
          objects/
          rooms/
          npcs/


`scripts` lives next to `src` and contains 1 directory for each respective directory. It's pretty simple, room scripts live in rooms, npc scripts in npc, etc. The behaviors directory will be covered later. For each file in its respective directory (aside from behavior, once again... read on) it will have a name most likely like [vnum].js, e.g., `scripts/rooms/1.js` would be the script for the room with vnum/location 1. The localization file for each script will be located at its respective directory under `l10n/` with the name being the _exact_ name of the script including the extension with `.yml` concatenated, e.g., `scripts/items/1.js` will have its localization file at `l10n/scripts/items/1.js.yml`. See the Localization section of the wiki for what those files look like.

## Entity Scripting
Scripting for rooms, objects and npcs is all identical and a script may look similar to this

    exports.listeners = {
        playerLeave: function (l10n)
        {
            return function (player, players)
            {
                players.broadcastAtL10n(player, l10n, 'SLIDE', player.getName());
            }
        }
    };

You will define the listeners by attacthing them as closures to the `exports.listeners` object. The direction function itself will take as its parameter an instance of `Localize` which will be used when localization is done for the player. The function then returns the listener that will be attached. The arguments passed to _that_ are defined by the `emit('event', args...)` call when the event is triggered so either look at the Events section of the wiki for a most-likely incomplete list or simply grep the codebase.

## Behavior Scripting

Behaviors are neat little things to let you share listeners between rooms, npcs, and objects.

### Attaching Behaviors

Let's say we're creating two weapons and we want them both to have basic `wield` and `remove` listeners and don't need anything custom, their definitions would look like:

    -
      vnum: 1
      short_description:
        en: "a dagger"
      keywords:
        en: [ "dagger", "short", "pointy" ]
      description:
        en: "A very point dagger. Edges are a bit dull though."
      room: 1
      behaviors: "wieldable"
    -
      vnum: 2
      short_description:
        en: "a longsword"
      keywords:
        en: [ "long", "sword", "longsword" ]
      description:
        en: "A fairly plain, although sharp, steel longsword."
      room: 1
      behaviors: "wieldable"

You'll notice the `behaviors` key in the definition. The value of this key is a comma-separated list of behaviors to attach to the item. The listener priority is left to right so if you have the following definition `behaviors: "wieldable,notwielded"` and both behaviors defined `wield` listeners the one first in the list will take priority and any later behaviors which define `wield` listeners will skip the assignment (though any other non-conflicting listeners on that behavior _will_ be assigned.)

### Creating Behaviors

#### Where They Live
Behaviors will live in their respective directory under `scripts/behaviors/`: item behaviors in `scripts/behaviors/items/`, etc. Unlike Entity scripts behaviors have meaningful names as the name of the script corresponds to how a builder will reference it in the `behaviors` definition. Similar to Entity definitions the localization file can be found in its respective directory under `l10n/`. However, it does not have the file extension (yeah, sorry, I can change it if you bitch). Example: `scripts/behaviors/items/wieldable.js` will have its localization at `l10n/scripts/behaviors/items/wieldable.yml`

#### What's In Them

This is where behavior scripts become identical to Entity scripts again. There is no difference between how you write a behavior script and an entity script so look up if you forgot.
