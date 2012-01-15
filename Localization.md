To send text to the user it's done via localized strings; a user creates a player and selects their language and all the text in the game (Aside from skills currently) is in their chosen language. Now, the translating doesn't happen automatically, localization is simply the tool you use to provide the translated text. Localization is commonly referred to as l10n and will be here because it's annoying to keep typing.

## Methods at your disposal
To get text to the user you have a number of methods. These assume you have an instance of the player which you always do if they're A) logged in, or B) past the 'locale' stage of character creation

### Localized methods
```js
	player.writeL10n (l10n, key, ...) // Send a string to user
	player.sayL10n ""                 // writeL10n + newline
	players.broadcastL10n ""          // sayL10n to all users
	players.broadcastExceptL10n (player, l10n, key, ...) // broadcastL10n except a given user
	players.broadcastAtL10n (player, l10n, key, ...) // broadcastL10n only at a certain player's location
```
### Raw methods
```js
	player.write (string) // send a raw string to the user
	player.say (string)   // write + newline
	players.broadcast (string) // say() to each player
	players.broadcastExcept (player, string) // broadcast to all except given player
	players.broadcastAt (player, string) // broadcast to all at given player's location
```

## Practical Example
Let's the example of the [`drop` command](https://github.com/shawncplus/ranviermud/blob/master/src/commands.js#L41)

```js
	if (!item) {
		player.sayL10n(l10n, 'ITEM_NOT_FOUND');
		return;
	}
```
In `src/commands.js` there is a file-global variable called `l10n` which is set in the `configure` method which is called during the [`load` method](https://github.com/shawncplus/ranviermud/blob/master/ranvier#L127) in the main `ranvier` command, and it will get passed as the first argument. The second argument, as described above, is the key. This key corresponds to a key in the defined [`l10n_file`](https://github.com/shawncplus/ranviermud/blob/master/src/commands.js#L17). `ITEM_NOT_FOUND` in the localization file would look something like this:

```yaml
ITEM_NOT_FOUND:
    en: "You don't see that here."
    es: "ES-You don't see that here."
```

As you can see there is the key and that has key:value pairs for each locale. A player that chose English would see `You don't see that here.`, a player that chose Spanish would see `ES-You don't see that here.` Obviously strings you have would be really translated, I've simply differentiated them for the sake of this example.

## Detail of L10n Files
See the respective section for where l10n files are stored for each module (commands, skills, etc.). However, when creating your own, if you're making a new module (races for example) is to put the file in a logically separated directory. If the module is specific to a script put it in `l10n/scripts/yourstuffhere.yml` instead of crowding the top-level directory.

## Tokens in L10n Strings
It's a very common situation wherein you want one part of a string localized but also want to send data to a player. Let's take the example of display a skill's description to a user in the `skills` command:

```yaml
SKILL_DESC:
    en: "Description: $[1]"
    es: "ES-Description: $[1]"
```
As you can see there is a `$[1]` token inside the string, this refers to the 1st argument passed to the l10n method after the key (see the list above). The tokens are 1-indexed, not 0-indexed. The l10n method which uses that entry would look like this:

```js
player.sayL10n(l10n, 'SKILL_DESC', skill.description);
```

## Color
Yes, color is supported and it's done via the [https://github.com/TrevorBurnham/sty](https://github.com/TrevorBurnham/sty) library. See the link for full description and details but here is a quick example:

```yaml
SKILL_COOLDOWN:
    en: "Cooldown: <magenta>$[1]</magenta>"
    es: "Cooldown: ES-<yellow>$[1]</yellow>"
```