This page lists examples of things you can do with PacketEventsSK. This page is made for you to understand the syntax and ideas of package management, do not just copy paste the listed content.
## Welcome Message
```applescript
on join:
    create new fake text display entity 2 blocks infront of player for player and store it in {_display}:
        set fake display content of the fake entity to "<rainbow>WELCOME %player's name%"
        set fake display billboard of the fake entity to center
 
    create new fake interaction entity 2 blocks infront of player for player and store it in {_interactable}:
        set fake interaction height of the fake entity to 1
        set fake interaction width of the fake entity to 2
        set {-interactables::%player's uuid%} to fake entity id of the fake entity

    wait 5 seconds

    kill fake entities {_display} and {_interactable}
    clear {-interactables::%player's uuid%}

on interact entity receive netty processed:
   if fake entity id of event-packet is not {-interactables::%player's uuid%}:
      stop

   send "Welcome %player's name%"
```
<img width="600" height="280" alt="image" src="https://github.com/user-attachments/assets/4d795b54-8cc5-40b8-a91c-3dab386e7120" />

## Sign Exploit
This example makes use of a sign exploit described in [MC-265322](https://bugs.mojang.com/browse/MC/issues/MC-265322) and on [wurst wiki](https://wurst.wiki/sign_translation_vulnerability). It can be used to see which mods are or aren't installed on a connected player. (and is thus very powerful for anti cheating purposes)

Basically the way it works:
1. server sends a fake sign with a line having a translatable component or keybind component (WrapperPlayServerBlockChange and WrapperPlayServerBlockEntityData)
2. server forces the client to open the editor of the sign (WrapperPlayServerOpenSignEditor)
3. server forces the client to close the editor (WrapperPlayServerCloseWindow)
4. client closes the editor and as a response sends the "new content" (which is unchanged) to the server (WrapperPlayClientUpdateSign **received by server on line 89**)
5. server reads the new content: if it parsed the translatable/keybind component it has the keybind set and thus has the mod otherwise not
```applescript
using queues

import:
    # packets
    com.github.retrooper.packetevents.wrapper.play.server.WrapperPlayServerOpenSignEditor
    com.github.retrooper.packetevents.wrapper.play.server.WrapperPlayServerBlockChange
    com.github.retrooper.packetevents.wrapper.play.server.WrapperPlayServerCloseWindow
    com.github.retrooper.packetevents.wrapper.play.server.WrapperPlayServerBlockEntityData

    # util
    com.github.retrooper.packetevents.util.Vector3i
    com.github.retrooper.packetevents.protocol.world.blockentity.BlockEntityTypes
    com.github.retrooper.packetevents.protocol.world.states.WrappedBlockState
    com.github.retrooper.packetevents.protocol.world.states.type.StateTypes

    # util - NBT
    com.github.retrooper.packetevents.protocol.nbt.NBTCompound
    com.github.retrooper.packetevents.protocol.nbt.NBTString
    com.github.retrooper.packetevents.protocol.nbt.NBTList
    com.github.retrooper.packetevents.protocol.nbt.NBTByte
    com.github.retrooper.packetevents.protocol.nbt.NBTType

on load:
    delete {-blackListedKeybinds::*}
    add "key.freecam.toggle" to {-blackListedKeybinds::*}
    add "key.freecam.playerControl" to {-blackListedKeybinds::*}
    add "key.freecam.tripodReset" to {-blackListedKeybinds::*}
    add "key.freecam.configGui" to {-blackListedKeybinds::*}

local function createSignNBT(keybind: string) :: object:
    set {_lines} to new NBTList(NBTType.STRING) 

    set {_json} to "{""keybind"":""%{_keybind}%""}"
    set {_emptyJson} to "{""text"":""""}"

    {_lines}.addTag(new NBTString({_json}))
    {_lines}.addTag(new NBTString({_emptyJson}))
    {_lines}.addTag(new NBTString({_emptyJson}))
    {_lines}.addTag(new NBTString({_emptyJson}))

    set {_frontText} to new NBTCompound()
    {_frontText}.setTag("messages", {_lines})
    
    set {_root} to new NBTCompound()
    {_root}.setTag("front_text", {_frontText})

    return {_root}


function startKeybindChecks(p: player):
    set {_uuid} to uuid of {_p}
    
    # We add every keybind to our list TWICE. 
    # Why? Because reading a Queue automatically deletes the item.
    # We need to read it once to send the packet to the player,
    # and read it a second time to check their answer when they reply!
    set {_doubleList::*} to empty list
    loop {-blackListedKeybinds::*}:
        add loop-value to {_doubleList::*}
        add loop-value to {_doubleList::*}
        
    # Initialize the queue with the doubled list
    set {-keybindQueue::%{_uuid}%} to a new queue of {_doubleList::*}
    checkNextKeybind({_p})

function checkNextKeybind(p: player):
    set {_uuid} to uuid of {_p}
    # POP 1: Removes the first instance to send the packet
    set {_keybind} to first element of {-keybindQueue::%{_uuid}%}
    
    if {_keybind} is set:
        check({_p}, {_keybind})
    else:
        # Queue is empty, player passed all checks
        delete {-keybindQueue::%{_uuid}%}

function check(p: player, keybind: string):
    set {_pos} to new Vector3i(x coord of {_p}, y coord of {_p}, z coord of {_p})
    set {_blockState} to WrappedBlockState.getDefaultState(StateTypes.OAK_SIGN)

    set {_blockPacket} to new WrapperPlayServerBlockChange({_pos}, {_blockState}) # makes the player see block at {_pos} as {_blockstate}
    set {_setTextPacket} to new WrapperPlayServerBlockEntityData({_pos}, BlockEntityTypes.SIGN, createSignNBT({_keybind})) # adds the necessary nbt data (the sign lines content) to the block at {_pos}
    set {_signPacket} to new WrapperPlayServerOpenSignEditor({_pos}, true) # forces the player to open the sign editor of the block at {_pos}
    set {_closeWindowPacket} to new WrapperPlayServerCloseWindow() # forces player to close sign editor (and thus send the data we read which is WrapperPlayClientUpdateSign) see line 89
    set {_revertBlockPacket} to new WrapperPlayServerBlockChange({_pos}, WrappedBlockState.getDefaultState(StateTypes.AIR)) # makes the player see block at {_pos} as air
    
    send packet {_blockPacket}, {_setTextPacket}, {_signPacket}, {_closeWindowPacket} and {_revertBlockPacket} to {_p} # sends the packets (order sensitive)

on packet update sign receive sync processed: 
    set {_p} to event-player
    set {_uuid} to uuid of {_p}
    
    if {-keybindQueue::%{_uuid}%} is set:
        
        # POP 2: Removes the second instance to verify the packet response
        set {_expected} to first element of {-keybindQueue::%{_uuid}%}
        
        set {_updateSignPacket} to event-packet
        set {_text} to {_updateSignPacket}.getTextLines()[0]
        
        if {_text} is not {_expected}:
            delete {-keybindQueue::%{_uuid}%}
            kick {_p} due to "Unsupported client modification detected!"
        else:
            # Check passed, move to the next keybind in the queue
            wait 1 tick
            if {_p} is online:
                checkNextKeybind({_p})
                
on join:
    wait 3 seconds
    startKeybindChecks(player)
```