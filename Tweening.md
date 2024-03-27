For a list of tween eases, check [this page](https://api.haxeflixel.com/flixel/tweens/FlxEase.html).

**Please note that starting a tween with a tag of a currently running tween will cancel that running tween.**

# Note Tweening
### noteTweenX(tag:String, note:Int, value:Dynamic, duration:Float, ?ease:String)

Does a tween on a receptor's X position.

`tag` - The name of the tween, it will be used in a callback of onTweenCompleted(tag) when it has finished.

`note` - Opponent's notes are 0, 1, 2 and 3, respectively. The player's notes are 4, 5, 6, 7 respectively.

`value` - Target value on the tween end.

`duration` - How much time it will take for the tween to end.

`ease` - The tweening method used, such as circOut or linear, leave blank for linear.

### noteTweenY(tag:String, note:Int, value:Dynamic, duration:Float, ease:String)

Do a tween on a receptor's Y position
### noteTweenAngle(tag:String, note:Int, value:Dynamic, duration:Float, ease:String)

Do a tween on a receptor's Angle value
### noteTweenAlpha(tag:String, note:Int, value:Dynamic, duration:Float, ease:String)

Do a tween on a receptor's Alpha value

# Object Tweening
### doTweenX(tag:String, vars:String, value:Dynamic, duration:Float, ease:String)

Do a Tween on an object's X value.

Calling this function will cancel another tween that is using the same tag!

`tag` - The name of the tween, it will be used in a callback of onTweenCompleted(tag) when it has finished.

`vars` - The value to tween. This is usually the name of the thing you want to tween.

`value` - Target value on the tween end.

`duration` - How much time it will take for the tween to end.

`ease` - The tweening method used, such as circOut or linear, leave blank for linear.

### doTweenY(tag:String, vars:String, value:Dynamic, duration:Float, ease:String)

Do a Tween on an object's Y value.

### doTweenAngle(tag:String, vars:String, value:Dynamic, duration:Float, ease:String)

Do a Tween on an object's Angle value.

### doTweenAlpha(tag:String, vars:String, value:Dynamic, duration:Float, ease:String)

Do a Tween on an object's Alpha value.

### doTweenZoom(tag:String, vars:String, value:Dynamic, duration:Float, ease:String)

Do a Tween on a Camera's Zoom.

`vars` should be either `camGame`, `camHUD`, or `camOther`.
### doTweenColor(tag:String, vars:String, targetColor:String, duration:Float, ease:String)

Do a Tween on an object's color

`targetColor` - The color the object will have when the tween ends (must be in hexadecimal).

# Cancelling Tweens
### cancelTween(tag)

Cancels a tween using the `tag`.

This does not reset the tween, and the value will be at the position it was before the tween was cancelled.