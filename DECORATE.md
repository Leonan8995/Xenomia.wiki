This page only covers GLOOME's extensions to DECORATE.
For information on standard DECORATE, see [the ZDoom Wiki page](http://zdoom.org/wiki/DECORATE).

### Action functions
* **A_GiveScoreToTarget(int score = [actor's Score property])**

*I will likely redo this, probably removing this function*. Self explanatory.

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

### Actor properties
* **Score int AmountToGive**

The behaviour of this will change later. Currently, sets the default for *A_GiveScoreToTarget*.

* **VisibleFilter int Pointer**

See [this thread](http://forum.zdoom.org/viewtopic.php?f=34&t=31497) for info.

* **NoHeal str ActorName[, int Inherited]**

Disallows this actor from being healed by ActorName, and if Inherited is 1, anything that inherits from it.

### Misc. Extensions
const() expressions are now allowed. See [this thread](http://forum.zdoom.org/viewtopic.php?f=34&t=31516) for more info.

The tracer of a Healer (ie, an Archvile) is set to its Healee, and vice versa.

