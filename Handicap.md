Handicap is used to make the game even for players with different skill levels.
A handicap value of 1 means that there is no handicap, and values more than 1 means the game is harder.
For example, if your handicap is 2, you will deal 50% damage to opponents while they will deal 200% damage to you.
Handicap values less than 1 do the opposite.
Handicap impacts damage but not knockback.

There are 2 types of handicap: voluntary and forced.
-	Voluntary handicap can be set by client via the `cl_handicap` [CVar](CVars).
	-	`cl_handicap 2`.
	-	For obvious reasons, you can't set it to be less than 1.
	-	You can specify whether the handicap affects given or taken damage with `cl_handicap_damage_given` and `cl_handicap_damage_taken`.
-	Forced handicap can be set by the server and can be less than 1.
	-	For example, by the [Dynamic handicap](Dynamic-handicap) [mutator](Mutators).
