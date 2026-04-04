This page will teach you very in-depth about the different properties and methods that build a modifier so you can make any type of modifier and juice every utility given to the max.

## GammodModifier (the main class)
```haxe
class YourCoolModifier extends GammodModifier
{
	public function new()
	{
		super(moduleId, type, defaults);
	}
}
```
* `moduleId` | A `String` that will be used as the Modifier's ID and the Module ID too (since, remember, `GammodModifier`s are `Module`s).
* `type` | A `GammodModType` (see below) that will define the type of the modifier.
* `defaults` | An annonymous structure that needs at least to contain a `default_value` field and can have an optional `pre_default` field. Better explained below in this page.

## GammodModType (modifier types)
You pass the type of the modifier as the second parameter in the `super()` function.

```haxe
class YourCoolModifier extends GammodModifier
{
	public function new()
	{
		super('YourCoolModifier', GammodModType.SWITCH, {default_value: false});
	}
}
```

The `value` property's value depends completely in the modifier's type.

These are all the modifier types you can get from the `GammodModType` enum:

* `GammodModType.SWITCH` | `value` will get `true` or `false` as values.
* `GammodModType.LIST(values:Array<String>)` | `value` will get its value from the array specified in `values`.
* `GammodModType.INTRANGE(min:Int, max:Int, step:Int)` | `value` will get values from `min` to `max`, `step` defines how much you increase/decrease the value with each click.
* `GammodModType.FLOATRANGE(min:Float, max:Float, step:Float)` | `value` will get values from `min` to `max`, `step` defines how much you increase/decrease the value with each click.

## Default value and pre-default value
Look at this bit of code from the `GammodCustomScrollSpeed` modifier.

```haxe
class GammodCustomScrollSpeed extends GammodModifier
{
	public function new()
	{
		super('GammodCustomScrollSpeed', GammodModType.FLOATRANGE(1.0, 4.0, 0.1), {default_value: 2.0, pre_default: 'Disabled'});

		display_name = 'Custom Scroll Speed';
		colors = [0xffff9900, 0xffff4d00];
		multiplier = 
		{
			fromValue: false, // If true, other values will be ignored and the added multiplier will be generated directly from the value.
			addition: null, // The value we'll work with for the mult (read more).
			reversable: null, // If true, values below default will invert the added multiplier. (value: 0.5 (default: 1, step_value: 0.1); addition: 1; mult => -5)
			perStep: null // If true, multiplier will be `addition` times the amount of steps away from the value. If not, `addition` will just be added if the value is not default.
		};
		description = 'SHARES SCROLL SPEED BETWEEN SONGS';
	}
...
}
```

Check the `super()` function out.

The `default_value` field states that the modifier should start with that value (which needs to make sense in the context of the `GammodModType` you chose).

Now, you could leave `default_value` alone, but you can also add the field `pre_default` to make the modifier start with that value and then switch to `default_value` when you change the value of the modifier. That way you can make `GammodModType.INTRANGE` or `GammodModType.FLOATRANGE` modifiers start with a value like `"HELLO"` and when you change the value it will start acting as a numeric modifier. It's a bit hard to explain, but check how the **Custom Scroll Speed** modifier acts when you change its value; it starts with "**Disabled**", and then it switches to **2** so you can configure the exact value you want. Then it'll ask players to double click **[CTRL]** to set the modifier back to "**Disabled**"!

## Properties
These should all be changed only while in the constructor of the modifier (in `new()`).

* `display_name` | The `String` that will show up as title for the modifier. Gets reduced into its initials automatically when you deselect the modifier.
* `prefix` | A `GammodMorpheme` that defines what will be appended before the value in the menu, purely visual, (see [GammodMorpheme](https://github.com/Zelta-Deluxe/Gammod/wiki/Modifier-properties#gammodmorpheme) below).
* `suffix` | A `GammodMorpheme` that defines what will be appended after the value in the menu, purely visual, (see [GammodMorpheme](https://github.com/Zelta-Deluxe/Gammod/wiki/Modifier-properties#gammodmorpheme) below).
* `colors` | An `Array` that defines the colors used for this modifier. Currently only the first value from the array is used, which defines the color of the title.
* `description` | The `String` that defines which is the description displayed in the bottom section of the menu.
* `banned_platforms` | An `Array` that should only have up to two `GammodPlatform`. Defines which platforms the modifier will not appear at, (see [GammodPlatform](https://github.com/Zelta-Deluxe/Gammod/wiki/Modifier-properties#gammodplatform) below).
* `banned_songs` | An `Array` of `Strings` which represent IDs for songs the modifier will automatically disable when entering them. This list can and is encouraged to be expanded by other mods in runtime for better compat.
* `multiplier` | Contains data about the mulitplier this modifier gives. Since this variable needs very different values depending on the modifier's type, there's more details in the [Multiplier](https://github.com/Zelta-Deluxe/Gammod/wiki/Modifier-properties#multiplier) section down below.

## The `value` property
For your modifier to work differently depending on the value the player has set for it, you must use the `value` property along `if` or `switch` statements to define different behaviours. Like in this bit from the **Perfect Only** modifier:

```haxe
class GammodPerfectOnly extends GammodModifier
{
...
	override public function onCountdownStart(event:CountdownScriptEvent)
	{
		super.onCountdownStart(event);
		
		if (!isDefault() && GammodOptions.get('modifierEffects'))
		{
			switch (value) //Here we check the current value of the modifier and do different stuff depending on it
			{
				case 'Purple':
					PlayState.instance.scoreText.color = 0xFFffaeff;
					PlayState.instance.scoreText.borderColor = 0xFFbb4f8a;
				case 'Golden':
					PlayState.instance.scoreText.color = 0xFFFDF62B;
					PlayState.instance.scoreText.borderColor = 0xFFFA501C;
			}
			PlayState.instance.scoreText.borderSize = 2;
		}
	}
}
```

## Methods
Here are some methods included in the `GammodModifier` class that you can use to ease stuff up!

* `isDefault()` | Returns `true` if `value == default_value`; returns `false` if not. Also has `pre_default` in mind.
* `isMobile()` | Returns `true` if the build we're at is a mobile one, (bit pointless since `0.8.4`, we now have `#if #end` statements).
* `playstate()` | Shortcut for the current instance of `PlayState`, since modifiers usually take action in this state.
* `pause()` | Shortcut for the current instance of `PauseSubState`, (actually just returns the current substate, which might not be pause sometimes).

## Multiplier
The `multiplier` property of a modifier varies a lot depending on the modifier type. Here are the different ways you need to define `multiplier` depending on the type:

* For `GammodModType.SWITCH`:
```haxe
multiplier = null; //Unranked modifier
// or
multiplier = 0.0; //Mult will apply if value != default_value
```

* For `GammodModType.LIST(['value1', 'value2', 'value3'])`:
```haxe
multiplier = [0.0, null, null]; //Index matches with the values in the type definition, null entries are unranked
// or
multiplier = [0.0, 0.5, 1.0]; //Mult applies depending on the selected index
```

* For `GammodModType.INTRANGE(0, 100, 5)` and `GammodModType.FLOATRANGE(0.0, 5.0, 0.5)`:
```haxe
multiplier = {
	fromValue: false, // If true, other values will be ignored and the added multiplier will be generated directly from the value.
	addition: 0.1, // The value we'll work with for the mult (read more), put null here to unrank the modifier
	reversable: true, // If true, values below default will invert the added multiplier. (value: 0.5 (default: 1, step_value: 0.1); addition: 1; mult => -5)
	perStep: true // If true, multiplier will be `addition` times the amount of steps away from the value. If not, `addition` will just be added if the value is not default.
};
```

## GammodMorpheme
Morphemes are annonymous structures that **Gammod** uses to define prefixes and suffixes. Perfect to better explain what your modifier does, like showing **percentages** or **multipliers** ("**%**" or "**x**").

This is how you write one (no import needed):

```haxe
class PercentageModifier extends GammodModifier
{
	public function new()
	{
		super('PercentageModifier', GammodModType.INTRANGE(0, 100, 5), {default_value: 50});

		display_name = 'Percentage Modifier';
		description = "Hehe taxes";
		prefix = {shape:'%', at_default:false};
		suffix = {shape:'%', at_default:true};
	} //If value == 30, it would look show up like this: %30%
...
}
```

The `shape` field is a `String` defining what will show before/after the value. Remember you can use spaces too.

The 'at_default' field tells **Gammod** to not show the prefix/suffix if `value == default value`, (has `pre_default` in mind too). In the example, `prefix` will only show if `value != default value`, and `suffix` will always show!

## GammodPlatform
A utility enum used by **Gammod** to define the two different platforms.

It's imported and used this way:

```haxe
import gammod.modifiers.GammodPlatform; //Package may change later, not too well organized.
...

class SecretModifier extends GammodModifier
{
	public function new()
	{
		super('SecretModifier', GammodModType.LIST(['secret', 'not too secret', 'doxxed']), {default_value: 'secret'});

		banned_platforms = [GammodPlatform.PC(false), GammodPlatform.MOBILE(true)]; //Both PC and MOBILE are banned! Won't show up anywhere!
	}
...
}
```

The `false` and `true` as parameters define wether the ban is a `hard_ban` or not. A `hard_ban` makes the modifier not even get registered by **Gammod**, not doing so just hides it from the menu.