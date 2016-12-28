```
world:
  groups:
    wanted_criminals: WANTEDCRIMINALS
    jailed_criminals: JAILED
    escaped_criminals: FUJITIVES
  bounty:
    damage: 76
    escaped: 1500
    murder: 2400
    jailed_pvp: 10
  times:
    jailed_bounty: -20
    escaped_bounty: 1
    wanted_bounty: 0
    outofcell_day: 0
    outofcell_night: 15
  npc:
    max_warning_damage: 3
    max_distance_guard: 25
    protect_only_assigned: false
  player_notices:
    escaped:
      distance: 125
      delay: 0.2
    arrested:
      distance: 125
      delay: 0.4
    murder:
      distance: 125
      delay: 0.3
  jails:
    spawnjail:
      id: 00000000-0000-0000-0000-000000000000
      name: Spawn City Jail
      region: jail_regionname
      bounty:
        escaped_bounty: 5500
      times:
        jailed_bounty: -25
      player_notices:
        escaped:
          distance: 250
      event_commands:
        player_arrested: []
        player_escaped: []
        player_released: []
      cell_locations:
        0: world,10,1,10
        1: world,20,1,20
```