## ORB API offers the ORBScript interface which is used to structure scripts.

### Provided are 3 unique [frameworks](https://orbclient.com/api/com/osrsbots/orb/scripts/framework/package-summary.html) for creating scripts;
* Script
* LoopingScript
* TaskScript

[ORBScript](https://orbclient.com/api/com/osrsbots/orb/scripts/framework/ORBScript.html) is the root type of all 3 frameworks - and as such they all share common methods such as onStart(), onPlayerLogin(), and more!

What makes each framework different is how they are executed.

## Script and LoopingScript
Script and LoopingScript are nearly identical and execute on loop(). The difference being that [LoopingScript#loop()] returns an `int` (https://orbclient.com/api/com/osrsbots/orb/scripts/framework/LoopingScript.html) and [Script#loop()](https://orbclient.com/api/com/osrsbots/orb/scripts/framework/Script.html#loop()) is a `void`.

**Script#loop()** has a default loop delay of `1-1000ms` the loop delay can be changed at any time by using [ScriptUtil#setLoopDelay()](https://orbclient.com/api/com/osrsbots/orb/api/util/ScriptUtil.html)

**LoopingScript#loop()** return an integer that represents the length to delay before the next loop, a positive integer will represent a ms delay (eg; 1000 = 1s) whereas a negative integer will represent a game tick delay (eg; -2 = 2 game ticks)


**NOTE:** You can also use [Delay.ticks()](https://orbclient.com/api/com/osrsbots/orb/api/util/Delay.html#ticks(int)) to delay for a certain amount of ticks - in any type of script framework!


## TaskScript