Nades
=====
Nades is a [mutator](Mutators), giving all players offhand nades that can be primed then thrown.

Nades come in a variety of types.
They can be thrown by holding then releasing the `hook` bind (default: `E`), or tapping `drop weapon` (default: `G`) to load then tapping it again to throw.
NOTE: if you have a [Grappling Hook](Weapons#grappling-hook) [weapon](Weapons) with you, you will have to use `drop weapon`, since `hook` conflicts with the hook.
Press `F8` to switch nade types.

---

Nade types
==========

Normal
------
![](assets/images/nades/luma/nade_normal.png) ![](assets/images/nades/default/nade_normal.png)

![normalnade](uploads/7e75ed16f04358a1297c0cd1363a5e03/normal.jpg){width="450"} ![normalboom](uploads/f087361a52e91df6459df22e3926f412/normalboom.jpg){width="450"}

The (normal) grenade explodes after a short delay, dealing damage to nearby players.
If other nade types are destroyed before they detonate, they instead explode similar to this, without doing their special effects.
Make sure you remember to throw it, or else it will blow up in your hands!

Napalm
------
![](assets/images/nades/luma/nade_napalm.png) ![](assets/images/nades/default/nade_napalm.png)

![napalm](uploads/eab7d20707a37db964faeca5b624648a/napalm.jpg){width="450"} ![napalmboom](uploads/07e424e85718e7f40cf524183384b0e6/napalmboom.jpg){width="450"}

Detonates after a short delay, spreading fiery napalm globs around in a fountain.
The napalm fire balls burn for a while, igniting players who get too close.

Ice
---
![](assets/images/nades/luma/nade_ice.png) ![](assets/images/nades/default/nade_ice.png)

![nitroFixed.jpg](uploads/9cf0f3851a9479d7fcadbf44d326f0cd/nitroFixed.jpg){width=456 height=338} ![nitroboom](uploads/4790da4757c57d879be55493c95b6857/nitroboom.jpg){width="450"}

Detonates after a short delay, freezing any enemies who walk within the explosion radius for a few seconds after the explosion.
While frozen, players can't move or shoot, leaving them vulnerable to damage, but if left too long they'll unfreeze and run away!

Translocate
-----------
![](assets/images/nades/luma/nade_translocate.png) ![](assets/images/nades/default/nade_translocate.png)

![translocate](uploads/ee94f06409a122191a74d70e1e2250bd/translocate.jpg){width="450"} ![translocateboom](uploads/1487c855c09637affb13c6cfeaaae994/translocateboom.jpg){width="450"}

The Translocate nade detonates after a short delay, teleporting you to where it detonated.
If this grenade is destroyed by an attacker, it will deal some damage to them.

A common use of this nade is saving yourself from the void in space maps, however mastering this is very tricky.

Spawn
-----
![](assets/images/nades/luma/nade_spawn.png) ![](assets/images/nades/default/nade_spawn.png)

![spawnnade](uploads/77f2c9768bec14f7b5c5cfd68452886f/spawnnade.jpg){width="450"}

The Spawn nade detonates after a short delay, temporarily setting your spawnpoint to where it detonated.
You will respawn from this point 3 times, by default.
It's useful for cases where you want to go back to some point on the map after you die.

Heal
----
![](assets/images/nades/luma/nade_heal.png) ![](assets/images/nades/default/nade_heal.png)

![healing](uploads/22b3273ceedc7cbf526f7b7e8a719828/healing.jpg){width="450"} ![healingboom](uploads/606e3175f20a9274b9c651f5b8fea151/healingboom.jpg){width="450"}

Detonates after a short delay, temporarily creating a healing orb which lasts for several seconds.
If your teammates enter the orb they'll recover health, but if enemies enter the sphere they'll be harmed.

Pokenade (monster nade)
-----------------------
![](assets/images/nades/luma/nade_monster.png) ![](assets/images/nades/default/nade_monster.png)

![monsternade](uploads/3a0322703abb471d604d3b65b778bd53/monsternade.jpg){width="450"} ![monsternadeboom](uploads/f453f36f7b04dd48c0747fc9075f4895/monsternadeboom.jpg){width="450"}

Detonates after a short delay, spawning one of the five [monster](Monsters) types.
Four monsters can be alive at one time.

Monster options include:
-	Zombie: Medium speed melee attacker. Can be ridden for movement speed higher than running (but not as fast as strafe jumping).
-	Spider: High speed melee attacker. Drops 25 health on death.
-	Wyvern: Flying monster.
-	Shambler: Large, slow melee attacker. Drops 100 health on death.
-	Random: Spawns a random choice of the above.

More info about monsters [here](Monsters).

Entrap
------
![](assets/images/nades/luma/nade_entrap.png) ![](assets/images/nades/default/nade_entrap.png)

![entrap](uploads/15add5938094995589a7d569e9195f24/entrap.jpg){width="450"} ![entrapboom](uploads/e846c4dac00937a4bcef89c5fe961291/entrapboom.jpg){width="450"}

Detonates after a short delay, temporarily creating an orb around the point where it detonated for several seconds.
Players and projectiles that enter the sphere will be slowed down, including yourself.

Veil
----
![](assets/images/nades/luma/nade_veil.png) ![](assets/images/nades/default/nade_veil.png)

![veil](uploads/9ad5f03fe196de135e03f281cdd4cc62/veil.jpg){width="450"} ![veilboom](uploads/88071dccb47d650aacd31c719eadb6b6/veilboom.jpg){width="450"}

The Veil nade detonates after a short delay, temporarily creating an orb around the point where it detonated for several seconds.
Players inside the orb will be invisible to those outside it, if they're on the same team as the nade's owner.

Ammo
----
![](assets/images/nades/luma/nade_ammo.png) ![](assets/images/nades/default/nade_ammo.png)

Detonates after a short delay, temporarily creating an orb which lasts several seconds.
If your teammates enter the orb they'll recover ammo, and if enemies enter the sphere they'll lose ammo.

This does not impact weapon magazines, so it won't reload your weapons for you, unlike the [Ammo buff](Buffs#ammo).

Darkness
----
![](assets/images/nades/luma/nade_darkness.png) ![](assets/images/nades/default/nade_darkness.png)

The Darkness nade detonates after a short delay, creating a dark field which temporarily blinds enemies who enter it.

This is sort of the opposite of the [Veil nade](#veil).

---

## Notes for developers
Nades source codes are in [this directory](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/tree/master/qcsrc/common/mutators/mutator/nades).

If you are creating a server for yourself to play with the nades, you need to enable nades first.
These [CVars](CVars) are recommended (you can toggle in the console while writing `g_nades` and pressing TAB to display info of these CVars):
-	`g_nades 1 // activate nades in the game`
-	`set g_nades_nade_damage 150 // normal nade explosion damage`
-	`set g_nades_bonus 1 // adding number of extra nades when it's obtained after time bonus`
-	`set g_nades_bonus_client_select 1 // allow client side selection of bonus nade type`
-	`set g_nades_bonus_max 3 // maximum number of bonus grenades`
-	`set g_nades_bonus_type 3 // type of the bonus grenade. 1:normal 2:napalm 3:ice 4:translocate 5:spawn 6:heal 7:pokenade 8:entrap`
-	`set g_nades_bonus_score_time 5 // time when someone is scoring, makes adding fast one nade extra more`
-	`set g_nades_heal_foe -5 // when someone is not ally of the healing orb will take damage during a certain time if this is inside the orb`
-	`set g_nades_nade_lifetime 3.5`
-	`set g_nades_nade_maxforce 2000`
-	`set g_nades_nade_minforce 400`
-	`set g_nades_nade_newton_style 0 // 0 is absolute, 1 is relative (takes into account player speed), 2 is something in between`
-	`set g_nades_napalm_ball_damage 110 // napalm explosion damage`
-	`set g_nades_napalm_ball_lifetime 4 // napalm burning time after exploded`
-	`set g_nades_napalm_burntime 3 // napalm burn time when someone is burning with those flames`
-	`set g_nades_entrap_time 15 // entrap orb time`
-	`set g_nades_nade_refire 10`
-	`set g_nades_veil_radius 720 // veil orb radius size`
-	`set g_nades_veil_time 6 // veil orb time`
-	`set g_nades_ice_freeze_time 2 // How long the ice field will last`
-	`set g_nades_ice_health 1 // How much health the player will have after being unfrozen`
-	`set g_nades_ice_teamcheck 0 // Don't freeze teammates`
-	`set g_nades_ice_explode 1 // Whether the ice nade should explode again once the ice field dissipated`
-	`set g_nades_spawn_count 1 // number of times player will spawn at their spawn nade explosion location`
-	`set g_nades_spread 0.04 // random spread offset of throw direction`

After setting these, it can be necessary to restart the server, so type `restart` to apply the changes.
Instead of doing this manually, you can put those variables in a _.cfg_ file.
Save the variables inside _nades.cfg_ empty file and save it in _xonotic/data_ folder.
In the game, when you are playing in your own server, execute in the console: `exec nades.cfg` and restart if necessary.
