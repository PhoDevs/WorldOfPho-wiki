# Battle Game
The Battle Game is a tile-placement duel on a small checkerboard. You and an enemy take turns placing pieces, then both boards are scored and the higher total wins.

## Starting a run
Before a run you choose:
- **Difficulty:** this sets how many battles are in the run.
- **Terrain:** pick one, or leave it on Random.
- **Board size:** 4x4 or 6x6.

| Difficulty | Battles in the run |
|---|---|
| Easy | 1 |
| Medium | 3 |
| Hard | 5 |
| Brutal | 9 |

You can also pick the enemy type. If you don't, the run gets harder as it goes: the first third of the battles are Wolf Packs, the middle third are Bears, and the last third are Rivals.

## Enemies
| Enemy | How it plays |
|---|---|
| Wolf Pack | Weak. Places at random with Pawns, Watchtowers, Claws and Bites. |
| Bear | Medium. Adds Soldiers to attack you. No magic. |
| Rival | Dangerous. Has access to nearly all pieces and plays intelligently. |

## Preparing a battle
Before each battle you pick which pieces from your collection to bring. Everything you own can go into your hand, including several Kings.

## Placing pieces
- The board is a checkerboard. You place only on the dark tiles. The enemy places only on the light tiles.
- You can have only one King on the board at a time.
- Many pieces are rotatable. Their effect applies to the tile they face.

## Scoring
When all pieces are down, every piece scores its points plus any effects. Effects resolve in this order, from the top-left tile across each row:
1. Terrain bonuses
2. Protection (Shield, Dome)
3. Removal (Black Hole)
4. Negation (Mage, Sleep), unless the target is protected
5. Buffs
6. Debuffs (Soldier, Druid), unless the target is protected

If your score is equal to or higher than the enemy's, you win the battle.

## Pieces
| Piece | Points | Effect |
|---|---|---|
| Pawn | 1 | None. |
| Soldier | 2 | -1 to the enemy piece it faces. |
| Claw | 1 | -1 to the enemy piece it faces. +1 base on Indoors. |
| Bite | 2 | -2 to the enemy piece it faces. Enemy only. |
| Mage | 1 | Negates the piece it faces. |
| Shield | 3 | Can't be negated or debuffed. |
| Dome | 5 | Protects all adjacent allies from negation and debuffs. |
| Sleep | 4 | Negates every adjacent piece, allies too. |
| Black Hole | -2 | Removes the piece it faces from the board. |
| Clergy | 3 | +1 to each allied piece on a diagonal. +1 base on Indoors. |
| Druid | 3 | Halves each adjacent enemy's total, rounded down. +1 base on Forest, Outdoors or Plain. |
| Watchtower | 2 | +4 if placed in a corner. |
| Tree | 5 | Scores only if it touches no other piece. +2 on Swamp. |
| Sail | 2 | On Waterside, +2 to each adjacent ally. |
| Wind | 3 | On Desert, pushes each adjacent tile one space away if there is room. |
| King | 0 | +7 if all four diagonal neighbours are your Soldiers. |

## Terrain
| Terrain | What it changes |
|---|---|
| Indoors | Claw and Clergy get +1 base. |
| Outdoors | Druid gets +1 base. |
| Forest | Druid gets +1 base. |
| Plain | Druid gets +1 base. |
| Swamp | Tree gets +2. |
| Waterside | Sail boosts adjacent allies by +2. |
| Desert | Wind pushes adjacent tiles away. |

## Rewards
Winning a single battle pays no coins. Coins are paid only when you complete the whole run, and you get the same amount as XP (XP boosts apply).

| Difficulty | Run reward |
|---|---|
| Easy | 50 coins |
| Medium | 200 coins |
| Hard | 500 coins |
| Brutal | 1,200 coins |

Winning battles also counts toward battle [Achievements](Achievements), such as winning your first battle, win streaks, and beating Wolf Packs, Bears and Rivals.

## See also
- [Getting Started](Getting-Started)
- [Leveling and XP](Leveling-and-XP)
- [Currencies](Currencies)
- [Achievements](Achievements)
- [Missions](Missions)
- [Prestige](Prestige)
