## Level 1

- Boss spawns every 5 minutes
- 15 minutes total

Max Enemies - number of enemies that can exist on the map at the same time maxEnemies (bosses ignore this limit)

### Waves

- Wave 1
  - Type: `GI`
    - MinEnemies: `5`
    - SpawnChance: `0.05`
  - Duration: `30`
- Wave 2
  - Type: `GI`
    - MinEnemies: `10`
    - SpawnChance: `0.05`
  - Type: `Attack Dog`
    - MinEnemies: `1`
    - SpawnChance: `0.05`
  - Duration: `30`
- Wave 3
  - Type: `GI`
    - MinEnemies: `30`
    - SpawnChance: `0.05`
  - Type: `Attack Dog`
    - MinEnemies: `2`
    - SpawnChance: `0.05`
  - Duration: `60`
- Wave 4
  - Type: `GI`
    - MinEnemies: `50`
    - SpawnChance: `0.05`
  - Type: `Attack Dog`
    - MinEnemies: `3`
    - SpawnChance: `0.05`
  - Duration: `180`
- Wave 5 (Boss wave)
  - Type: `GI`
    - MinEnemies: `50`
    - SpawnChance: `0.1`
  - Type: `Attack Dog`
    - MinEnemies: `3`
    - SpawnChance: `0.05`
  - Duration: `180`

### Spawn Events

- Event 1 (Let the dogs out)
  - StartTime: `60`
  - Type: `Attack Dog`
    - Count: `3`
    - Offset: `top right`
- Event 2
  - StartTime: `180`
  - Type: `GI`
    - Count: `10`
    - Offset: `left`
  - Type: `GI`
    - Count: `10`
    - Offset: `right`
- Event 3 (boss)
  - StartTime: `300`
  - Type: `Tanya`
    - Count: `1`
    - Offset: `random`