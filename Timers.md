**Please note that starting a timer with a tag of a currently running timer will cancel that running timer.**
# Starting Timers
### runTimer(tag:String, ?time:Float = 1, ?loops:Int = 1)

Runs a timer for a specified duration and loop count.

`tag` - Once the timer is finished, it will do a callback of onTimerCompleted(tag, loops, loopsLeft).

`time` - Optional value, how much time it takes to finish a loop. Default value is 1.

`loops` - Optional value, how much loops should it do, if it's set to 0, it will repeat indefinitely. Default value is 1.

# Cancelling Timers

### cancelTimer(tag:String)

Cancels a timer using the `tag`.