Packet Entities can be seen as a player specific entity, only a set of player's can see the entity.

## Creation
You can create a packet entity using the builder
`create new packet %type% entity at %location% for %viewers%`
Here are some examples
```nginx
#All of these functionally do the same.
command fakeplayer:
    trigger:
        create new packet player entity at player for all players:
            set packet skin of the packet entity to player's skin

command fakeplayer:
    trigger:
        create new packet player entity at player for all players and store it in {_e}
        set packet skin of {_e} to player's skin

command fakeplayer:
    trigger:
        create new packet player entity and store it in {_e}
        add all players to packet receivers of {_e}
        spawn {_e} at player
        set packet skin of {_e} to player's skin
```
## Management
You can store these entities in variables but you can also use their respective UUID or entity ID.
```nginx
command fakeplayer:
    trigger:
        create new packet player entity at player for all players:
            set packet skin of the packet entity to player's skin
            add the packet entity uuid of the packet entity to {-uuid::*}
            add the packet entity id of the packet entity to {-id::*}

command lookup <text>:
    trigger:
        loop {-uuid::*}:
             if {-uuid::*} contains arg-1 parsed as uuid:
                  send "Found %packet entity with entity uuid %loop-value%"

        loop {-id::*}:
             if {-uuid::*} contains arg-1 parsed as integer:
                  send "Found %packet entity with entity id %loop-value%"
```