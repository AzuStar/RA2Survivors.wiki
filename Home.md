### Player Input

Default: AWSD
Virtual Mouse Joystick

Player can move around the map in any direction.

When colliding with the enemy, player has higher physics body mass and can push through enemies.

### Player Character

Player can select a character before the beginning of the game.

When the character is selected, player character spawns in the centre of game level.

All characters have a weapon and a passive. Each character have their own passive and weapon.

Character can gain experience, experience level requirements for the next level `100*1.1^current_level`.

Experience sources: experience orbs that drop when killing enemies.

Character has health with base health of 100, when health reaches 0, it is game over.

Character takes damage when colliding with enemies.

### Upgrades System

Weapon and passive are 2 character abilities which can be permanently upgraded.

They have a choice of 2 of upgrades each in the step, consisting of 3 steps, total 6 upgrades for each ability.

When user levels up, probability rolled to improve weapon or passive with uniform chance.

Regardless of what ability (passive or weapon) is rolled, player will be offered 2 choices in the step. After selection the next step in the rotation is given. For example, if step 1 of weapon upgrades contains upgrades: "Piercing bullets" & "Better Scope", and step 2 contains: "Damage Improvement" & "Gold Handle", first time player gets a weapon upgrade, they can choose between "Piercing bullets" & "Better Scope", the second time, they can choose between "Damage Improvement" & "Gold Handle".

![image](https://github.com/AzuStar/RA2Survivors/assets/52426335/76a14d15-cc5f-4347-b1cc-f1cff1fef6d0)

```
// TODO
// When player reaches the end of the rotation of steps, the rotation will loop around and restart at the beginning.
```

Player is given an upgrade after picking up crate when defeating each boss. The upgrade is chosen automatically by taking the list of all upgrades that were already upgraded at least once and selected randomly with equal chance.

### Enemies

Enemies spawn outside of visible screen in a small range referred to as spawn range and start moving toward the player. When, enemies end up outside of spawn range, they are despawned.

Enemies spawn according to the current wave, spawn timer is set to 1 second. Wave lasts for some `wave_duration` time.

During any particular wave, there will be a list of enemies with settings:
- type of enemy
- number of enemies that should be on the map `minEnemies`
- spawn chance past number of `minEnemies`
- `currentCount`, that is incremented when enemy is spawned

Global state variables:
- `currentEnemies` that is a number of all enemies currently spawned on the map
- maximum number of enemies that can exist on the map at the same time `maxEnemies` (bosses ignore this limit)

When timer is executed, global `currentEnemies` is checked against `maxEnemies`. If currentEnemies is above, the spawn is skipped. Otherwise, local enemy `currentCount` is checked against `minEnemies`. If above, a spawn chance is used as additional check to roll on whether enemy should be spawned. If below or spawn chance check is successful, `max(1, rand(3,5) % (minEnemies-currentEnemies))` enemies are spawned in random place within spawn range, local `currentCount` is incremented, global `currentEnemies` is incremented.

### Spawn Events

A level has a list of spawn events, which provide a custom way of spawning enemies independent of waves. They ignore any limit checks and are always executed. Each event contains:
- list of enemies
  - type of enemy
  - enemy count to spawn
  - location offset from player location
- when to execute

### Bosses

Bosses are special type of enemy units that are spawned only through spawn events and have higher stats than regular enemies. On death, they drop pickup-able upgrade crates.

### Entity

Base class for Player and enemy units. It contains stats:
- movement speed
- damage
- current health
- max health
- health regeneration in 5 seconds
- experience dropped
- current experience
- level
- attack speed
- experience gain rate

Health regeneration will be executed in update loop and heal entity every frame.

### Player Entity

Player weapons have a reload mechanic (cooldown before firing again). Weapons fire every `WeaponReloadSpeed/AttackSpeed` seconds.

