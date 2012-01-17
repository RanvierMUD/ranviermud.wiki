This page will go over how to extend the codebase: adding new commands, new events, new room/player/item properties, etc.

## Commands

Commands for the game are added by making a new file in `commands/`. Seriously, that's it. The name of the file (minus the .js) will be what the player types.

### Format of a command

An example command for a `who` command would look something like this and be placed in the file `commands/who.js`.

```javascript
    exports.command = function (rooms, items, players, npcs, Commands)
    {
        return function (args, player)
        {
            players.each(function (p) {
                player.say(p.getName());
            });
        };
    };
```

The `exports.command` will be a function that takes 5 parameters, each of which correspond to the game state objects (rooms is all of the rooms, players are all connected players, etc.) except Commands which is simply the Commands object itself if you need to manipulate it for some reason. This function closes over the command's actual functionality.

The function takes two arguments: args and player. `args` is the string of whatever they typed after the command, it's a string instead of an array just for flexibility's sake; you can split it and tokenize it however you choose. `player` is the player that executed the command. Also available to each function is 4 "globals" for lack of a better term: npcs, rooms, items, and players. Each corresponds to the entire set of loaded respective entities. As you can see above I can iterate over every connected player, there is an equivalent method for all of the "globals" though you can refer to each class individually for other methods (E.g., `players.broadcast`.) If your command returns false it will indicate to the user that it's an invalid command, this may be useful if you want to do authentication for a user's role when executing the command to obscure its existence to a player without permissions.

See some of the built-in commands distributed in `commands/` for more examples of localization, searching for items in the room, etc.

### Aliasing

You'll notice that after the end of the definition for the Commands object there is a few examples of aliasing. This may be changed in the future to not be required but for not if you want the player to be able to type `l` instead of `look` it'll have to be done via aliasing. Simply `alias('alias', 'target_command');`. This is done in `src/commands.js`, not in the command file itself. (Yeah, I know it sucks, I'll fix it really soon)

## Events

An event in the codebase is any time you want to take input from the player. Though this is possible in literally anywhere the `player` object is available to keep the code semantically separated it's easier to keep it in the `Events` object. Very much like the `Commands` object the `Events` object has a property called `events` which is where you will add new events. There are two types of events: staged and one-off. Let's go over both.

### Staged Events

Staged events make it easy to take input from the player in stages, player login would be an example, wherein you want to have multiple instances of input from a player but logically contain that within one event. Staged events take at least two parameters: the first, `arg`, will either be an instance of the player if the event is happening after the login stage, or an instance of the raw Socket; the second, `nextstage` is the stage that is going to take place. Any arguments after that you're free to use as you please

Here is an example staged event:

```javascript
	forge: function (arg, nextstage, selection, success)
	{
		// Here you will set your default/starting stage
		stage = stage || 'list';

		// these are event-specific variables and are neither required
		// or shared with other events
		selection = selection || null;
		success   = success   || false;

		// For localization purposes (see the section on localization)
		if (arg instanceof Player) {
			l10n.setLocale(arg.getLocale());
		}

		// the gen_* functions are helpers to generate indeed other helpers
		// that make dealing with staged events easier
		var next   = gen_next('forge');
		var repeat = gen_repeat(arguments, next);

		// These methods may not actually exist, it is just an example
		var list = items.getByType('forgable');
		list.filter(function (item) {
			return player.getSkillPercentage('forge') >= item.getRequiredSkill();
		});

		switch (stage)
		{
		case 'list':
			// render a list of forgable items to the user
			for (var i = 0; i < list.length; i++) {
				player.say(sprintf("%-4d) %s", i+1, item.getShortDesc(player.getLocale())));
			}
			// To get input from the user if arg is a player you will use
			// arg.getSocket().once, if it is a raw Socket you'll use arg.once.
			// In either case the once('data', fun) method will set a listener on the
			// next time the user enters text and capture it instead of sending it to the
			// command parser
			arg.getSocket().once('data', function (selection) {
				// Once this method is called the argument to it will be the raw data sent
				// by the player in a Buffer object, to make that usable call toString()
				selection = parseInt(selection.toString(), 10);
				// this is an example of repeat. It will simply recall this event
				// with the same arguments that were passed to it originally
				if (selection < 1 || selection > list.length || isNaN(selection)) {
					// See the Localization section of the wiki
					arg.sayL10n(l10n, 'INVALID_FORGE_SELECTION'));
					return repeat();
				}
				// We've gotten a valid selection from the user so proceed to the next stage
				// next() takes at least 2 arguments which are exactly like the arguments to
				// the event itself but instead of the second argument being an event it is
				// a stage of the current event. Any other parameters you may use as you
				// see appropriate
				next(arg, 'forge', selection);
			});
			break;
			case 'forge':
				selection = list[selection];
				// We want to halt all player input until the forging is done
				arg.getSocket().pause();

				// the easiest/most semantic separate for events like this, because the item
				// will most likely need to send very specific localized message is to make
				// this stage simply fire an event on the item itself instead of putting all
				// the logic for what happens when you forge an item here.
				selection.emit('forge', arg, function (success) {
					// after the forging is complete resume input and go to the cleanup stage
					arg.getSocket().resume();
					next(arg, 'done', selection, success);
				});
				break;
			case 'done':
				// while this stage isn't absolutely required it is generally good practice
				// to include a 'done' stage to allow you to do any cleanup
				player.sayL10n(l10n, success ? 'FORGE_SUCCESS' : 'FORGE_FAIL', selection.getShortDesc());
				break;
		}
	},
```

It's entirely possible and most likely preferred that instead of defining this entire block inside events.js that you define it in skills.js and link it here such as `forge: Skills.forge.event` or something along those lines.

### Once-off events

Once-off events are much simpler in that they only consist of a single `once('data', callback)` call and return the user back to where they were. A detailed example of this is `Events.events.commands` in `src/events.js` which parses user input for a valid game command.
