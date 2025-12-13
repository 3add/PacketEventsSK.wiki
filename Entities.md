Packet Entities can be seen as a player specific entity, only a set of player's can see the entity.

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