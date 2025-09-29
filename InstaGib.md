InstaGib
========

Overview
--------
InstaGib is a [mutator](Mutators) that replaces all [weaponry](Weapons) with the [Vaporizer](Weapons#vaporizer).
It is a powerful hitscan weapon that will immediately kill the target player in one shot (unless they have an Extra life).

InstaGib is a popular mutator that mixes well with almost all [gametypes](Gametypes) and may be included in many Xonotic servers.
When participating in an InstaGib match, one must have particularly good aim and conserve shots whenever possible, because if you run out of ammo for 10 seconds, you will suicide.

Rules
-----

-	Vaporizer
	-	Everyone spawns with the Vaporizer with 10 [Cells](Items#ammo)
	-	The Vaporizer consumes 1 Cell per shot
	-	If you don't have ammo for 10 seconds, you suicide and might lose a point (depends on the gametype)
	-	The secondary fire doesn't deal damage
-	Extra lives
	-	Extra lives act like [armor](Items#armor): if a player is shot while having one or more Extra lives, they will survive the shot but suffer a strong knockback
	-	The number of your extra lives is shown in the HUD as armor
-	Items and powerup replacements
	-	[Strength](Powerups#strength) is replaced with [Invisibility](Powerups#invisibility)
	-	[Shield](Powerups#shield) is replaced with [Speed](Powerups#speed)
	-	[Mega Health](Items#health) is replaced with an Extra life
-	If you take damage from the environment (e.g. lava), this will reduce the countdown timer when you run out of ammo. You can restore your health back to 100 by collecting ammo.

Collectibles and powerups
-------------------------

-	Vaporizer (dropped weapon): +5 Cells
-	Cells item: +5 Cells
-	Invisibility: makes you (nearly) invisible for 30 seconds
-	Speed: greatly increases your movement speed for 30 seconds
-	Extra life: grants you one or more extra lives (amount depends on settings)

Hints
-----

-	Cells ammunition may be difficult to find on some maps, but can be picked up readily from a downed player.

CVar
----
InstaGib is enabled with the [CVar](CVars) `g_instagib`.
Related CVars are `g_instagib_*` and `g_rm*`.
