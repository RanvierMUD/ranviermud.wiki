In the basic example in the codebase skills are attached to classes but, as with everything the codebase, that can easily be changed. Skills are also automatically assigned based on their level when the player levels up (there's no practicing or training.) You can change this behavior in [`scripts/players/player.js`](https://github.com/shawncplus/ranviermud/blob/master/scripts/player/player.js).

## Making a Skill
There are two types of skills: active and passive. Active skills are those which the player just activate and may or may not have a cooldown. Passive skills are those which are simply on all the time. Not a completely foreign concept.

At the moment all skills are in `src/skills.js` in the `Skills` object. The object is separated firstly by class, then the skill. Each skill definition must have the following format, there are other properties but those will be explained later:

```js
skillname: { // the skill_name is what the player will type if it's an active skill, passive skills still need
             // this and they all must be unique (within the class only, you can have two skills called
             // 'sprint' or something as long as they are in different classes
    type: string, // (passive|active)
    level: int,   // Level at which the skill is learned and given to the player
    name: string, // Currently the name and description are _not_ localized. May fix this later...
    description: string,  // The detailed description of the skill. Rule of thumb: If your description is a
                          // paragraph long the skill is probably doing too much crap
    activate: function, // This is what will be executed when a player uses a skill (in the case of an active
                        //  skill) or when the affect is applied (in the case of a passive skill)
}
```

## Making a Passive Skill
As mentioned above players don't activate passive skills, they're just on all the time. In terms of the codebase passive skills are either A) activated upon learning them OR B) activated upon logging in. So let's take a look at an example passive skill called Battle Hardened.

```js

battlehardened: {
	type: 'passive',
	level: 5,
	name: "Battle Hardened",
	description: "Your experience in battle has made you more hardy. Max health is increased by 200",
	activate: function (player)
	{
		player.addAffect('battlehardened', {
			activate:   function () {
				player.setAttribute('max_health', player.getAttribute('max_health') + 200);
				player.setAttribute('health', player.getAttribute('max_health'));
			},
			deactivate: function () {
				player.setAttribute('max_health', player.getAttribute('max_health') - 200);
				player.setAttribute('health', player.getAttribute('max_health'));
			},
			event: 'quit'
		});
	},
}
```

As you can see it's quite simple, we have a passive type, it's given at level 5, it has a name and a terse but detailed description followed by the `activate` body. The `activate` function for passive skills is only passed one argument: the player it is acting upon. We'll go over the details of the addAffect in the Affects section so... keep reading.

## Making an Active Skill
Active skills will almost always be more complex than passive skills since it will involve combat and will have to take into account certain failure conditions like: Can we use this in combat? Does it require a target? etc. So let's take a look at the skill Tackle as our example:

```js

tackle: {
	type: 'active',
	level: 2,
	name: "Tackle",
	description: "Tackle your opponent for 120% weapon damage. Target's attacks are slower for 5 seconds following the attack.",
	cooldown: 4,
	activate: function (player, args, rooms, npcs)
	{
		// ... stuff clipped here, see the src/skills.js for the lot

		if (player.getAffects('cooldown_tackle')) {
			player.say(L(player.getLocale(), 'warrior', 'TACKLE_COOLDOWN'));
			return true;
		}

		// ... stuff clipped here, see the src/skills.js for the lot

		var damage = Math.min(target.getAttribute('max_health'), Math.ceil(player.getDamage().max * 1.2));

		player.say(L(player.getLocale(), 'warrior', 'TACKLE_DAMAGE', damage));
		target.setAttribute('health', target.getAttribute('health') - damage);
		var original_speed = target.getAttribute('speed');
		if (!target.getAffects('slow')) {
			target.addAffect('slow', {
				activate: function () {
					target.setAttribute('speed', original_speed * 1.5);
				},
				deactivate : function () {
					if (target && target.isInCombat()) {
						target.setAttribute('speed', original_speed);
						player.say(L(player.getLocale(), 'warrior', 'TACKLE_RECOVER'));
					}
				},
				duration: 3
			});
		}

		// Slap a cooldown on the player
		player.addAffect('cooldown_tackle', {
			duration: 4,
			deactivate: function () {
				player.say(L(player.getLocale(), 'warrior', 'TACKLE_COOLDOWN_END'));
			}
		});

		return true;
	}
},
```

Let's take this apart piece by piece:

Firstly you'll notice this new attribute:
```js
	cooldown: 4,
```
This is has no purpose in determining the functionality of the skill, it is what the `skills` command uses to display information to the user. If you want the skill to have a hidden/secret/randomized cooldown don't put that here.

```js
		if (!player.isInCombat()) {
			player.say(L(player.getLocale(), 'warrior', 'TACKLE_NOCOMBAT'));
			return true;
		}
```
You'll notice that we're doing l10n a bit differently here, we're not using sayL10n, this is due to having to separating out the localization into different class files. The `L` method takes firstly the locale which is usually going to be the player's locale, then the class, then the key as usual; any extra arguments are passed to tokenize as normal.

## Adding/Apply Affects
Affects are attached to players/mobs and do things while they're active. Again, not a foreign concept. Like skills there are two types: event-based and duration-based. Event based affects activate then are not deactivated until a certain event is triggered or the player logs out. Duration based affects exactly what they sound like, they last a certain amount of time or until the player logs out.

### Common features
Each affect must, at bare minimum, have the following:

```js
player_or_npc.addAffect('effectname', {
	deactivate: function () { /* stuff that happens upon deactivation */ },
});
```

Deactivation, as a rule of thumb, will generally want to be a "rollback" of the activation (The exception being cooldowns or other weird stuff, but we'll go over that). The activate is optional because of cooldowns but generally you will have an activate method.

### Event Based Affects
If we go back to our Battle Hardened skill example which is a passive skill we get an idea of how to implement passive skills: 'quit' event based affects.

```js
player.addAffect('battlehardened', {
	activate:   function () {
		player.setAttribute('max_health', player.getAttribute('max_health') + 200);
		player.setAttribute('health', player.getAttribute('max_health'));
	},
	deactivate: function () {
		player.setAttribute('max_health', player.getAttribute('max_health') - 200);
		player.setAttribute('health', player.getAttribute('max_health'));
	},
	event: 'quit'
});
```
Here we have an affect that, upon activation is going to increase the max health then restore it. And upon deactivation, undo that. You'll notice the `event` property. This is the event that will trigger the affects deactivation. The event corresponds to an event on the `Player`, not a global event like `createPlayer` (See the Events section for a list of currently implemented events.) Simple as that.

### Duration Based Affects
We're going to take a look at two types of duration-based affects since they will be the most common patterns. Firstly, a mob debuff, then a cooldown timer.

#### Mob Debuff
There are couple ways to do mob debuffs: stacking and non-stacking. The difference is the former doesn't check to see if the affect is already applied or not. This is a non-stacking debuff called 'slow'. If you want multiple slow-like affects to be applicable to a target just give them different names like if you have a Mage "Slow" spell and a Warrior "Tackle" and you both want to take effect call one 'mage_slow' and the other 'warrior_slow' or something.

```js
if (!target.getAffects('slow')) {
	target.addAffect('slow', {
		activate: function () {
			target.setAttribute('speed', original_speed * 1.5);
		},
		deactivate : function () {
			if (target && target.isInCombat()) {
				target.setAttribute('speed', original_speed);
				player.say(L(player.getLocale(), 'warrior', 'TACKLE_RECOVER'));
			}
		},
		duration: 3
	});
}
```
So as mentioned there's the check to make sure it doesn't stack. Followed by the standard stuff: the name followed by the object defining the affect. The `activate` method will be applied immediately. We've already gone over `deactivate` so the interesting part here is `duration` which is the number of **seconds** the affect lasts. This is important not to confuse this with something like setInterval which uses **milliseconds**.

#### Cooldown Timer
Cooldown timers are a very common pattern and, thankfully, very simple to implement. There are two parts as seemingly everything dealing with affects has: The enforcement, then the application.

**Enforcement**
```js
		if (player.getAffects('cooldown_tackle')) {
			player.say(L(player.getLocale(), 'warrior', 'TACKLE_COOLDOWN'));
			return true;
		}
```
Passing an affect name to `getAffects` will return the affect instead of returning all affects so use that to check to see if an affect is currently applied to the player.

**Application**
```js
		// Slap a cooldown on the player
		player.addAffect('cooldown_tackle', {
			duration: 4,
			deactivate: function () {
				player.say(L(player.getLocale(), 'warrior', 'TACKLE_COOLDOWN_END'));
			}
		});
```

Simply add an affect called whatever you like though 'cooldown_skillname' is a good rule of thumb with _no_ `activate` method, a duration (or event) and a `deactivate` method. The `deactivate` can do whatever you like but sending a "skill is ready to use again" type of message isn't a bad idea.