Buffs
=====
Buffs is a [mutator](Mutators) that adds various [powerup](Powerups)-like collectibles, the "Buffs."
Buffs are little bonuses that improve your status effects or give you a special power.
A few buffs have a downside as well.

Usage
-----
To collect a buff, simply walk over it.
You can only have one buff at a time.
All buffs have a duration of 60 seconds.

You can sometimes drop a buff (thereby destroying it) by pressing the `drop key/flag` key (default: `F`).

Enabling buffs
--------------
Buffs are enabled in the Mutators menu (Multiplayer > Create > Mutators) or by setting the [CVar](CVars) `g_buffs` to `1`.
However, buffs will still only spawn on maps that support it.
For maps that lack support for buffs, you can also set the `g_buffs_replace_powerups 1`.
This will spawn buffs where [Powerups](Powerups) would've normally spawned.

---

List
====
This is a list of all buffs:
-	[Ammo](#ammo)
-	[Bash](#bash)
-	[Disability](#disability) (disabled by default: `g_buffs_disability`)
-	[Flight](#flight) (disabled by default: `g_buffs_flight`)
-	[Inferno](#inferno)
-	[Jump](#jump) (disabled by default: `g_buffs_jump`)
-	[Luck](#luck)
-	[Magnet](#magnet)
-	[Medic](#medic)
-	[Resistance](#resistance)
-	[Swapper](#swapper) (disabled by default: `g_buffs_swapper`)
-	[Vampire](#vampire)
-	[Vengeance](#vengeance)

Ammo
----
![](assets/images/buffs/luma/buff_ammo.png) ![](assets/images/buffs/default/buff_ammo.png)

Gives you infinite ammo until the buff expires, so you don't need to worry about running out of ammo.
It also removes the need to reload any [weapons](Weapons) that require reloading, like the [Rifle](Weapons#rifle) and [Overkill MachineGun](#overkill-machinegun).

Bash
----
![](assets/images/buffs/luma/buff_bash.png) ![](assets/images/buffs/default/buff_bash.png)

Increases the knockback force you deal, and makes you immune to knockback while the buff is active.
It also slightly increases the knockback you deal to yourself.

Disability
----------
![](assets/images/buffs/luma/buff_disability.png) ![](assets/images/buffs/default/buff_disability.png)

Causes your enemies and monsters to become stunned and slow down for a few seconds when you attack them.

This is particularly useful against speedy players, especially in [Capture the Flag](Capture-the-Flag).

Flight
------
![](assets/images/buffs/luma/buff_flight.png) ![](assets/images/buffs/default/buff_flight.png)

While you have the Flight buff, you can crouch while mid-air to switch your gravity, allowing flight.

Inferno
-------
![](assets/images/buffs/luma/buff_inferno.png) ![](assets/images/buffs/default/buff_inferno.png)

Sets any enemies or monsters you attack alight, dealing burn damage to them for several seconds.

Jump
----
![](assets/images/buffs/luma/buff_jump.png) ![](assets/images/buffs/default/buff_jump.png)

Greatly increases your jump height.
It also makes you immune to fall damage while the buff is active.

Luck
----
![](assets/images/buffs/luma/buff_luck.png) ![](assets/images/buffs/default/buff_luck.png)

Each attack has a chance of being a critical hit with greatly increased damage.

Magnet
------
![](assets/images/buffs/luma/buff_magnet.png) ![](assets/images/buffs/default/buff_magnet.png)

Greatly increases your item pickup range, collecting nearby items for you while.

Resistance
----------
![](assets/images/buffs/luma/buff_resistance.png) ![](assets/images/buffs/default/buff_resistance.png)

Greatly reduces your damage taken while the buff is active.
It also impacts the damage you deal to yourself.

Swapper
-------
![](assets/images/buffs/luma/buff_swapper.png) ![](assets/images/buffs/default/buff_swapper.png)

Allows you to press `drop weapon` to switch places with a nearby enemy once.

A common usage of this buff is to jump over the map's void, then swap with an enemy, to cause them to fall into the void.
The range that the buff works over is limited, so sometimes it may do nothing if there are no enemies nearby.

Vampire
-------
![](assets/images/buffs/luma/buff_vampire.png) ![](assets/images/buffs/default/buff_vampire.png)

Converts some of the damage you deal to enemies and monsters into health for yourself.

Vengeance
---------
![](assets/images/buffs/luma/buff_vengeance.png) ![](assets/images/buffs/default/buff_vengeance.png)

The Vengeance buff reciprocates a portion of the damage enemies deal to you back onto them, until the buff expires.

In some sense, it is the opposite of the [Vampire buff](#vampire).
