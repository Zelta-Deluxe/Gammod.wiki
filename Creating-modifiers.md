## Explanation
**Gammod** abuses the `Module` class the game uses for easy scripting to make a data-driven system to easily register modifiers without even touching **Gammod**'s code.


## Steps
File-wise, two files form a modifier. Its **script** (the module that defines how the module works), and its **fancy icon**! The icon is optional, in case of not finding a respective photo there's a default one. The icon goes in `images/ui/gammodMenu/icons`, and should have the name of the mod without the **Gammod** prefix, (more on that coming right up).

Now, create an `.hxc` file and create a `Module` inside it. Call the **file**, the **class** and **feed the `super()`** function this string: **`GammodMod_{name}`**, replacing `{name}` with whatever **ID** you want to give the modifier.

It is also **highly recommended** to scope your `Module` into the `PlayState` state, so it only processes when you're playing.

```haxe
class GammodMod_DesiredName extends Module
{
	public function new()
	{
		super('GammodMod_DesiredName');

		state = PlayState; // Scoping to "PlayState".
	}
}
```

## Modifier parameters
In order to work properly, a modifier needs a series of must-have variables to define its behavior (mainly to tell **Gammod** how to showcase it and treat it). These are the variables, their possible values and how they should be typed:

***

* `display_name` _String_ 

The text that will be displayed on the **Gammod** menu. When the modifier is not selected, all the initials will be extracted from here systematically, (`Gammod Cool Test` => `GCT`).

·

* `type` _String_

Enums are sadly not a thing I could get working, so you have to input any of the following values showed here:
* * `Switch`: Holds a `true` or `false` value.
* * `List`: Holds an `Array` of possible values.
* * `IntRange`: Holds an integer number bounded inside a range.
* * `FloatRange`: Holds an decimal number bounded inside a range.

·

* `default_value` _Variable_

The definition of the modifier's possible values and its starting value. Also used to check if the modifier is enabled (if `default_value` = `value` then the modifier is considered on). When going into Story Mode, all modifiers will revert into their starting (default) value.

A modifier with `type` `Switch` does not have the same default value as `List`, so this is what you should put inside `default_value` in each case:
* * `Switch`: A `Bool` value, either `true` or `false`.
* * `List`: An `Array` of `String`, including all the possible options the modifier has, the **first** one being the starting (default) one.
* * `IntRange` (CURRENTLY BUGGED): An `Array` of `Int`, its **first** value being the starting (default) one, its **second** one being the increment/decrement with each step, the **third** one being the minimum value and the **last** one being the maximum value.
* * `FloatRange`: An `Array` of `Float`, its **first** value being the starting (default) one, its **second** one being the increment/decrement with each step, the **third** one being the minimum value and the **last** one being the maximum value.

·

* `value` _Variable_

The **current value** the modifier has. The **Gammod** menu directly changes this variable when you tweak the modifier. You should use it to **define your modifier's behaviour**.

At your `Module` constructor (the `new()` function), **you should set up a line that looks like** `value = default_value;`, or `value = default_value[0];` in case your modifier is not a `Switch`.

·

* `color` _Int_

The color that will be used for the **Gammod** **menu background** when your modifier is selected and for the **text of your modifier**.

·

* `hidden` _Bool_

If `true`, the modifier will **not** show up in the **Gammod** menu, remaining unchangeable.


***

Obviously, any extra variables can be added too without any problems so you can code your modifiers properly.

These are examples of modifiers that can perfectly be registered:

```haxe
class GammodMod_Apples extends Module
{
	var display_name: String = 'How Many Apples'; // Would turn into "HMA".
	var type: String = 'IntRange'; // Types "default_value" into "Array<Int>".
	var default_value: Array<Int> = [0, 1, 0, 10]; // Default value, step amount, minimum value, maximum value.
	var value: Int;
	var color: Int = 0xFFFF0000; // Red.
	var hidden: Bool = true; // Will not show up in the Gammod menu.

	public function new()
	{
		super('GammodMod_Apples');

		value = default_value[0];
		state = PlayState;
	}

	override public function onSongStart()
	{
		// Use "value" as you want! Numeric values are usually better used as multiplier or additives, not with conditionals.
		trace('Do whatever you want with this value: ' + value);
	}
}
```
```haxe
class GammodMod_NoteSkin extends Module
{
	var display_name: String = 'Note Skin'; // Would turn into "NS".
	var type: String = 'List'; // Types "default_value" into "Array<String>".
	var default_value: Array<String> = ['Vanilla', 'HD', 'Circles']; // Default value, other selectable values...
	var value: String;
	var color: Int = 0xFF00FF00; // Green.
	var hidden: Bool = false; // Does show up in the Gammod menu.

	public function new()
	{
		super('GammodMod_NoteSkin');

		value = default_value[0];
		state = PlayState;
	}

	override public function onSongStart()
	{
		// Your code that loads whatever thing you need depending on the current "value".
		trace('Current value: ' + value);
		switch (value)
		{
			case 'Vanilla':
				// Code if "value" is 'Vanilla'.
			case 'HD':
				// Yup.
			case 'Circles':
				// You name it.
		}
	}
}
```

## What now?
These are vanilla `Module`, which are constantly fed with callbacks that you can use at your own will to make your modifier work as you want! It is recommended that you use the `value` variable as your condition checker, so **Gammod** actually has a role in your modifier.