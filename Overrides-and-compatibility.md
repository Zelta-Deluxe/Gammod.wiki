## Health bar
**Gammod** adds two modifiers (**Health Gain** and **Health Drain**) that mess around a bit with how the health bar looks. 

`GammodPlayModule.hxc` contains two `FlxSprite` called `leftHealthBarColor` and `rightHealthBarColor`, which are only used for tweening their `color` property. Since `FlxBar` individual colors can't be tweened (or I haven't found a way to do so), I just update the bar colors with the colors of the two `FlxSprite` every frame, which gives the effect of tweening the bar colors.

There's also two variables called `leftHealthBarColorFinal` and `rightHealthBarColorFinal`, which contain the color that each bar side will tween to at the end of these effects, (in case you're changing the bar's default color and want to make it compatible, you can change these values to your liking).

Both **Health Gain** and **Health Drain** contain a variable called `pulseColor`, (**Health Drain** having a second `pulseHardColor` variable), that contain the respective color the bar will change to when the effects of the mods are activated. This detail can also ruin some mods, so have it in mind. Access them via `ModuleHandler.getModule()` to make them pulse to your desired color.

## Playback rate
**Playback Rate** is a vanilla thing made accessible by **Gammod**. Most mods don't have it in mind when using time values, but **they should**, (specially if they want a good compatibility with this mod). My advice is to **divide any time based value** like durations or animation speeds by `PlayState.instance.playbackRate` (specially in the game camera, HUD is fine). For example, I had to adapt some chart events like **Focus Camera** or **Zoom Camera** to have their duration modified by `playbackRate` so they're timed with the song, (and it is still missing to make event-rich songs like **2hot** sync correctly).

## Registering note kinds
**Gammod**'s Auto Play modifier avoids note kinds from a list of bad notes any mod can add their note kinds to.
Call this line after your custom note kind registers to add it to **Gammod**'s list:
```haxe
if (ModuleHandler.getModule('Gammod') != null) ModuleHandler.getModule('Gammod').addBadNote('yourNoteKindID');
```
Alternatively, you can also do this one:
```haxe
if (ModuleHandler.getModule('Gammod') != null) ModuleHandler.getModule('Gammod').badNotes.push('yourNoteKindID');
```