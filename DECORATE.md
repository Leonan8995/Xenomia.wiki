This page only covers Xenomia and GLOOME's extensions to DECORATE.
For information on standard DECORATE, see [the ZDoom Wiki page](http://zdoom.org/wiki/DECORATE).

## Capture Point Logic
### Action functions

* **A_CheckCapture(float range, string state, int flags)**

Updates the status of a capture point and jumps to "state" if the point has either been captured or decaptured. 
* __range__: Radius, in map units, that potential capturing players and minions must be within.
* __state__: A state to jump to if the point has been captured or decaptured.
* __flags__:
    * **CCF_CUBE**: Uses a cube to determine proximity. If this flag is not set, a sphere is used instead.

### Actor Properties

* **CaptureWeight int weight**

Used to determine how fast a player or monster can capture a capture point. Every call to A_CheckCapture will total the CaptureWeight of all eligible players and monsters within the capture radius. If the point is uncontested, its CaptureProgress will be increased by that total.

* **CaptureThreshold int threshold**

Used by capture points, determines how much time they will take to capture. If CaptureProgress is greater than CaptureThreshold, the point has been captured.

* **CaptureProgress int progress**

Used by capture points, set by A_CheckCapture. Normally starts at zero.

* **PossessingPlayer int playerNum**

The player number who currently owns this capture point. A value of -1 means that no player owns the point.

* **CapturingPlayer int playerNum**

Player number who is currently capturing or decapturing a capture point.


## General Additions
### Action functions

* **A_CustomMissile(string missiletype, float spawnheight, int spawnofs_horiz, angle angle, int aimflags, angle pitch)**

Aimflags now has CMF_TRANSFERTRANSLATION with a raw value of 256. This works exactly like SXF_TRANSFERTRANSLATION does for SpawnItem_Ex where the caller's translation is transferred to the newly spawned projectile.

* **A_GiveScore(int score, int ptr = AAPTR_DEFAULT)**

Gives score to an actor.

* **A_PlaySound(sound whattoplay = "weapons/pistol", int slot = CHAN_BODY, float volume = 1.0, bool looping = false, float attenuation = ATTN_NORM, float pitch = 1.0)**

This now has a pitch property.

* **A_UserPSprite(int layer = 1, state pspState = "")**

This works just about the same as A_GunFlash, but you have 16 of them.

* **A_ClearUserPSprite(int layer = 1)**

Clears the above, like A_ClearFlash.

* **A_FilterVisibility(int ptr_bitmask)**

See [this thread](http://forum.zdoom.org/viewtopic.php?f=34&t=31497) for info.

### Actor flags
* **PLAYER.NOFALLDEATH**

Prevents the player camera from lowering upon death.

* **ROLLSPRITE**

Allows an actor's sprites to rotate based on the actor's roll angle.

* **NEVERTARGET**

If set using A_ChangeFlag, any monsters currently targeting this one will stop targeting it the next time they call A_Chase.

### Actor properties
* **Score int AmountToGive**

Works like in ECWolf, gives score to the actor's target when it dies if the target is a player.

* **VisibleFilter int Pointer**

See [this thread](http://forum.zdoom.org/viewtopic.php?f=34&t=31497) for info.

* **NoHeal str ActorName[, int Inherited]**

Disallows this actor from being healed by ActorName, and if Inherited is 1, anything that inherits from it.

### Misc. Extensions
const() expressions are now allowed. See [this thread](http://forum.zdoom.org/viewtopic.php?f=34&t=31516) for more info.

The tracer of a Healer (ie, an Archvile) is set to its Healee, and vice versa.

