Relics mutator
==============
The Relics [mutator](Mutators) spawns several relics around the map, as [items](Items) that players can pick up and hold.
Each player can carry one relic at a time, and drops it when they die or press the `drop relic` button.
If not picked up after some time, a relic will respawn in another location.
Each relic grants a special ability to the player carrying it.
Currently, there are 16 relics.

*NOTE: This mutator is not committed to master yet. To test it, see the branch mirceakitsune/mutator\_relics in GIT.*  

*TODO: Test the mutator intensively and fix any possible remaining issues.*  
*TODO 2: Remove Runematch, as this mutator will replace it.*  
*TODO 3: Teach bots to go for relics, as low priority items.*  
*TODO 4: Show the relic you are carrying on the HUD.*  

Relic types
===========
**1 - Resistance:** The Resistance relic protects the player carrying it, by making him take less damage. Does not work while you have the [Shield Powerup](Powerups#shield).

**2 - Regeneration:** This relic slowly regenerates the carrier's health. It's not available when normal health regeneration is enabled, and therefore will not spawn by default.

**3 - Vampire:** The carrier of this relic is healed based on the damage he deals to his opponent. This relic will not spawn when the [Vampire mutator](Vampire) is enabled.

**4 - Ammo:** Slowly grants [ammo](Items#ammo) of all types to the owner. Excepts [Fuel](Items#ammo) when the [Fuel regenerator](Powerups#fuel-regenerator) is owned.

**5 - Damage:** The [weapons](Weapons) of those who have this relic do more damage. Does not work while you have the [Strength Powerup](Powerups#strength).

**6 - Splash Damage:** When the holder shoots someone, the damage is transmitted to those around the victim, harming them as well.  
*TODO: Make this relic not affect teammates.*

**7 - Firing Speed:** The player's weapons fires faster.

**8 - Disability:** A player shot by the owner of this relic is cursed for several seconds. Curses include: Slower movement, lower jump height, slower firing rate.

**9 - Team Boost:** Players carrying this relic boost teammates that get close to them. The boost also lasts for a few seconds after they leave the carrier's radius. This relic will only spawn in team games.

**10 - Speed:** Owners of this relic can run faster.

**11 - Jump:** Helps the player jump higher.

**12 - Flight:** Players fly around when they pick up this relic (just like observers)

**13 - Invisibility:** The player becomes transparent, making him harder to see and hit. This relic will not spawn when the [Cloaked mutator](Cloaked) is enabled.

**14 - Radioactive:** Those who get too close to the holder of this relic will take damage.  
*TODO: Make this relic not affect teammates.*

**15 - Resurrection:** If you die while holding this relic, you will be revived with your health to default spawn value. The relic then respawns in a different location. Does not work for suicides.

**16 - Vengeance:** When the carrier dies, he causes a big explosion that harms anyone who is close. The relic then respawns in a different location. Does not work for suicides.  
*TODO: Fix explosion particles, which are not showing for some reason.*

