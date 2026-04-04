This page will teach you step to step how to setup the simplest of the modifiers and clarify some stuff that might create confusion when you're making a modifier.

## Setting up your mod/addon
**Gammod** is made for mods to add their own modifiers without having to touch **Gammod**'s code. Let's say **Gammod** acts as some sort of API.

As usual, setup your mod with its `_polymod_icon.png` and more importantly, its `_polymod_meta.json`.

Now, you can create scripts inside your mod (anywhere, they just need to register, but preferrably in `{yourmod}/scripts/modules/mods/`, which is where **Gammod** stores them).

## Code for a modifier
**Gammod** introduces a class conveniently called `GammodModifier`. It extends from `ScriptedModule`, which means you can use them as you usually do with normal `Module` and use all the callbacks they offer, with the addition of having several fancy utilities to code the modifier's behaviour. I'll soon try to add my own callbacks for special occasions modifiers might find interesting to use.

**Gammod**'s `GammodModifier` class is imported and extended this way.

```haxe
import gammod.modifiers.GammodModifier;

class MyCoolModifier extends GammodModifier
{
	//Here, the fun stuff happens.
}
```

In this state the modifier will likely crash or give errors because we haven't defined the basic stuff for it.

We have to specify an ID, its type, and its default value.

To specify type, we need to do another import, `GammodModType`.

```haxe
import gammod.modifiers.GammodModifier;
import gammod.modifiers.GammodModType;

class MyCoolModifier extends GammodModifier
{
	public function new()
	{
		super('MyCoolModifier', GammodModType.SWITCH, {default_value: false});
	}
}
```

I used the most basic type here, `SWITCH`, which stands for a binary value (either `true` or `false`).

Right now the modifier will show up on the menu, but at its most default form. We need to specify a `display_name`, a `description`, some `colors`, and if you want the modifier to save your scores when you finish, we have to tweak the `multiplier` value too.

```haxe
class MyCoolModifier extends GammodModifier
{
	public function new()
	{
		super('MyCoolModifier', GammodModType.SWITCH, {default_value: false});

		display_name = 'My Cool Modifier'; //Will show up as "MCM" when not selected
		description = 'THE COOLEST MODIFIER YO!';
		colors = [0xFF00FFFF]; //Light cyan
		multiplier = 0.0; //No added multiplier
	}
}
```

The `display_name` is abbreviated when it is not selected. Its initials are used (which are automatically detected from the spaces the name has).

Right now the `colors` value is an array, but you don't need to define various colors, the first one in the array will be used for everything (for now).

The `multiplier` variable is at `0.0` so it adds 0 mult. to the total. Previously we didin't define it so it was at `null`, which marks the modifier as unranked, thus not saving your scores. Consider making it unranked on purpose though, in case your modifier is too cheaty.

## Icons
Your modifiers need icons. They're automatically chosen by **Gammod** following the `moduleId` of your modifiers. Put them in `{yourmod}/images/ui/gammodMenu/icons/`, and name them with the `moduleId` you gave your modifiers in your scripts. For example, **Gammod** has a modifier with its `moduleId` being `GammodGhostTapping`, so the file needs to be called `GammodGhostTapping.png`.

## Order of the modifiers
The modifiers in the Modifiers menu are ordered alphabetically. If you want your modifiers to appear grouped, I recommend you to add a prefix before the `moduleId` of your modifiers. If you want your modifiers to mix with the ones already in **Gammod**, add the prefix `Gammod` to them, since that's the prefix **Gammod** uses.

## Now what?
Now you got yourself a beautiful interactable modifier! Remember, it is a `Module`, so you can use all the callbacks you would normally use. It also has a `value` property, which you can use to make the modifier actually do the stuff you want depending on its value.

Let's check out the code for the `GammodGhostTapping` modifier, which might be the easiest to understand.

```haxe
import gammod.modifiers.GammodModType;
import gammod.modifiers.GammodModifier;

class GammodGhostTapping extends GammodModifier
{
	public function new()
	{
		super('GammodGhostTapping', GammodModType.SWITCH, {default_value: false});

		display_name = 'Ghost Tapping';
		colors = [0xff8df4ff, 0xffff4d00];
		multiplier = null;
		description = 'IGNORES PRESSING KEYS WITH NO NOTES';
	}

	public function onNoteGhostMiss(event)
	{
		if (isDefault()) return;
		event.cancel();
	}
}
```

Here, I use the `onNoteGhostMiss()` function from the `Module` class to detect when the player ghost taps.

Then I check if the modifier is at its default value or not, using the `isDefault()` function (which is built in `GammodModifier`). If it is, it means the modifier is off, so ghost tapping shouldn't be activated. If we are not in the default value, it means we activated it, and we can proceed to cancel the ghost miss!

Maybe you're confused because I didin't use `value`, but note that the previous code can be written like this too:


```haxe
import gammod.modifiers.GammodModType;
import gammod.modifiers.GammodModifier;

class GammodGhostTapping extends GammodModifier
{
	public function new()
	{
		super('GammodGhostTapping', GammodModType.SWITCH, {default_value: false});

		display_name = 'Ghost Tapping';
		colors = [0xff8df4ff, 0xffff4d00];
		multiplier = null;
		description = 'IGNORES PRESSING KEYS WITH NO NOTES';
	}

	public function onNoteGhostMiss(event)
	{
		if (!value) return; //It's literally the same!
		event.cancel();
	}
}
```

`value` adquires different values depending on the modifier type. I also recommend you to check out the code of the already existing modifiers in **Gammod** and the code in `GammodModifier.hxc` (which contains explanations for each of the variables and methods too); maybe you learn easier that way!

In the next section we'll talk a bit more in-depth about the different properties that build a modifier up and can be tweaked around to your liking!