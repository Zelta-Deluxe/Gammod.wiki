## Explanation
**Gammod** abuses the `Module` class the game uses for easy scripting to make a data-driven system to easily register modifiers without even touching **Gammod**'s code.


## Steps
File-wise, two files form a modifier. Its script (the module that defines how the module works), and its fancy icon! The icon is optional, in case of not finding a respective photo there's a default one. The icon goes in `images/ui/gammodMenu/icons`, and should have the name of the mod without the **Gammod** prefix, (more on that coming right up).

Now, create an `.hxc` file and create a `Module` inside it. Call the **file**, the **class** and **feed the `super()`** function this string: **`GammodMod_{name}`**, replacing `{name}` with whatever **ID** you want to give the modifier.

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
* * `IntRange`: An `Array` of `Int`, its **first** value being the starting (default) one, its **second** one being the increment/decrement with each step, the **third** one being the minimum value and the **last** one being the maximum value.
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
It is also **highly recommended** to scope your `Module` into the `PlayState` state, so it only processes when you're playing.