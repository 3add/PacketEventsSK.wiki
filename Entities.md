Packet Entities are player-specific entities - only a list of players can see the entity

## Creation
You can create a packet entity using the following builder: `create new packet %type% entity at %location% for %viewers%`

All these are functionally the same:
```applescript
command spawnfakeplayer:
    trigger:
        create new fake player entity at player for all players:
            set packet skin of the fake entity to player's skin

command spawnfakeplayer:
    trigger:
        create new fake player entity at player for all players and store it in {_e}
        set packet skin of {_e} to player's skin

command spawnfakeplayer:
    trigger:
        create new packet player entity and store it in {_e}
        add all players to fake entity viewers of {_e}
        spawn {_e} at player
        set packet skin of {_e} to player's skin
```

## Management
You may store these entities in variables or you can reference them by their UUID or entity ID:

```applescript
command spawnfakeplayer:
    trigger:
        create new packet fake entity at player for all players:
            set packet skin of the fake entity to player's skin
            add the packet entity uuid of the fake entity to {-uuid::*}
            add the packet entity id of the fake entity to {-id::*}

command lookup <text>:
    trigger:
        loop {-uuid::*}:
             if {-uuid::*} contains arg-1 parsed as uuid:
                  send "Found %packet entity with entity uuid %loop-value%"

        loop {-id::*}:
             if {-uuid::*} contains arg-1 parsed as integer:
                  send "Found %packet entity with entity id %loop-value%"
```