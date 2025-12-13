Packet Entities can be seen as a player specific entity, only a set of player's can see the entity.

You can create a packet entity using the builder
`create new packet %type% entity at %location% for %viewers%`
Here are some examples
```nginx
create new packet player entity at player for all players:
