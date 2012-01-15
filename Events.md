This is a very quick and dirty guide to the currently implemented events that you can hook into for stuff like affect deactivation.

## Player Events
* `quit`
    - Activated as the player quits the game but before their socket is closed. This is a good event to attach passive skill affects to. There are no default handlers attached to this

* `regen`
    - This is triggered by the `rtcombat` behavior after combat or when a player dies.
    - There _is_ a [default handler](https://github.com/shawncplus/ranviermud/blob/master/scripts/player/player.js#L4) attached to this which, surprise-surprise, regenerates the player's health at 1-20 health every two seconds.
    - This event triggers only at the _start_ of regeneration, not every tick during the regeneration process.

* `die`
    - Triggered when the player dies
    - Has a [default handler](https://github.com/shawncplus/ranviermud/blob/master/scripts/player/player.js#L75) attached which sends the player back to room 1, triggers the `regen` event, then docks them 10% of their current experience.

* `experience`
    - **Arguments**:
        * `exp` - The amount of experience the player gained
    - Is triggered whenever the player gains experience
    - There is a [default handler](https://github.com/shawncplus/ranviermud/blob/master/scripts/player/player.js#L23) attached which handles actually assigning the experience to the user and triggering the `level` event if necessary

* `level`
    - Triggered whenever the player gains a level
    - Has a [default handler](https://github.com/shawncplus/ranviermud/blob/master/scripts/player/player.js#L43) which has the logic to level up, reset experience, assign skills, etc.


## Item Events
* `wield`
    - **Arguments**
        * `room` - a `Room` instance of room the weapon is in
        * `player` - The player wielding the weapon
        * `players` - All players (In case you want to broadcast a message to the room or something)
    - This is triggered whenever a player uses the `wield` command and targets an item in their inventory. The `wieldable` behavior has basic implementations of this but you can certainly attach your own to the item (See the Scripting section)
* `remove`
    - **Arguments**
        * `player` - Player wielding the weapon
    - Triggered whenever a player uses the `remove` command, targeting the equipped weapon
* `parry`
    - **Arguments**
        * `player` - Player that is wielding the weapon
    - This event is triggered by the NPC `rtcombat` behavior whenever an NPC misses during their combat round

* `miss`
    - **Arguments**
        * `player` - Player that is wielding the weapon
    - This event is triggered by the NPC `rtcombat` behavior whenever the _player_ misses during their combat round
* `hit`
    - **Arguments**
        * `player` - Player that is wielding the weapon
    - This event is triggered by the NPC `rtcombat` behavior whenever the player connects with a hit during their combat round

## NPC Events
* `playerDropItem`
    - **Arguments**
        * `room` - The room the NPC is currently in
        * `player` - The player that dropped the item
        * `players` - Connected players
        * `item` - The item that was dropped
    - This is triggered whenever a player drops an item in a room. It is triggered on all NPCs in that room
* `combat`
    - **Arguments**
        * `player` - Player that attacked the NPC
        * `room` - The current room the player and NPC are in
        * `players` - Connected players
        * `npcs` - Currently loaded NPCs
        * `success` - A function which will be executed at the end of combat
    - This is triggered whenever a player uses the `kill` command. See the `rtcombat` Behavior for an example

* `playerEnter'
    - **Arguments**
        * `room` - Room the player walked into
        * `player` - Player that is entering the room
        * `players` - Connected players (for broadcastAt and such)
    - Triggered on all NPCs in the room a player walks into

## Room Events
* `playerEnter'
    - **Arguments**
        * `player` - Player that is entering the room
        * `players` - Connected players (for broadcastAt and such)
    - Triggered when a player walks into the room
* `playerLeave'
    - **Arguments**
        * `player` - Player that is entering the room
        * `players` - Connected players (for broadcastAt and such)
    - Triggered when a player walks out of the room