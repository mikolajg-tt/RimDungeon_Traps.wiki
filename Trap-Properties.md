# Trap Properties
The RimDungeon Trap module allows to add variety of properties to traps. All of them will be listed below.

### Number of Attacks
Number of attacks determines the chance of a trap to kill. Normally, a default Rimworld trap divides its damage by 5, and applies it 5 times. The higher the number of attacks, the more spread out the damage will be across all parts. A single attack trap is very likely to kill, or at least down a pawn in a single hit.

Datatype: int

Default: 5

Range: 1 to Trap Damage

### Armour Penetration
Armour Penetration determines percentage of the armour which the trap ignores. The higher the value, the higher the damage to heavily armoured targets.

Datatype: float

Default: 0.15

Range: 0 to 1

### Same Faction Spring Chance
Determines chance of a trap to affect a pawn of the same faction as the trap. 

Datatype: float

Default: 0.005 (Equivalent to 0.5 %)

Range: 0 to 1

### Wild Animal Spring Chance
Determines chance of a trap to affect an animal or a wild pawn.

Datatype: float

Default: 0.2 

Range: 0 to 1