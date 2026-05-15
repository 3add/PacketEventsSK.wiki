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
```

## Sign Exploit
Based on PacketEventsSK v1.1.0 with SkBee v3.22.1 on Paper v26.1.2

This example makes use of a sign exploit described in [MC-265322](https://bugs.mojang.com/browse/MC/issues/MC-265322) and on [wurst wiki](https://wurst.wiki/sign_translation_vulnerability). It can be used to see which mods are or aren't installed on a connected player. (and is thus very powerful for anti cheating purposes)

Basically the way it works:
1. server sends a fake sign with a line having a translatable component or keybind component (`clientbound block change` packet and `clientbound block entity data` packet)
2. server forces the client to open the editor of the sign (`clientbound open sign editor` packet)
3. server forces the client to close the editor (`clientbound close window` packet)
4. client closes the editor and as a response sends the "new content" (which is unchanged) to the server (`serverbound update sign` packet **received by server on line 57**)
5. server reads the new content: if it parsed the translatable/keybind component it has the keybind set and thus has the mod otherwise not
```applescript
on load:
    delete {-blackListedKeybinds::*}
    add "key.freecam.toggle" to {-blackListedKeybinds::*}
    add "key.freecam.playerControl" to {-blackListedKeybinds::*}
    add "key.freecam.tripodReset" to {-blackListedKeybinds::*}
    add "key.freecam.configGui" to {-blackListedKeybinds::*}

function createSignNBT(bind: string) :: nbt compound:
    set {_nbtString} to "{front_text:{messages:[{""keybind"":""%{_bind}%""},{""text"":""""},{""text"":""""},{""text"":""""}]}}"
    return nbt compound from {_nbtString}

function startKeybindChecks(p: player):
    set {_uuid} to uuid of {_p}
    
    delete {-keybindQueue::%{_uuid}%::*}
    
    loop {-blackListedKeybinds::*}:
        add loop-value to {-keybindQueue::%{_uuid}%::*}
        
    checkNextKeybind({_p})

function checkNextKeybind(p: player):
    set {_uuid} to uuid of {_p}
    
    set {_keybind} to first element of {-keybindQueue::%{_uuid}%::*}
    
    if {_keybind} is set:
        check({_p}, {_keybind})
    else:
        delete {-keybindQueue::%{_uuid}%::*}

function check(p: player, keybind: string):
    set {_pos} to vector of {_p}'s location

    set {_blockPacket} to a new clientbound block change packet:
        block position: {_pos}
        block state: oak sign[]

    set {_setTextPacket} to a new clientbound block entity data packet:
        block position: {_pos}
        block entity type: sign block entity type
        nbt compound: createSignNBT({_keybind})

    set {_signPacket} to clientbound open sign editor packet:
        block position: {_pos}
        sign side: front
    
    set {_closeWindowPacket} to a clientbound close window packet

    set {_revertBlockPacket} to new clientbound block change packet:
        block position: {_pos}
        block state: air[]
    
    # Sends the packets (order sensitive)
    send packet {_blockPacket}, {_setTextPacket}, {_signPacket}, {_closeWindowPacket} and {_revertBlockPacket} to {_p} 

on serverbound update sign packet async processed:
    set {_p} to event-player
    set {_uuid} to uuid of {_p}
    
    if {-keybindQueue::%{_uuid}%::*} is set:
        
        set {_firstIndex} to first element of indices of {-keybindQueue::%{_uuid}%::*}
        set {_expected} to {-keybindQueue::%{_uuid}%::%{_firstIndex}%}
        
        delete {-keybindQueue::%{_uuid}%::%{_firstIndex}%}

        set {_updateSignPacket} to event-packet
        set {_text} to {_updateSignPacket}.getTextLines()[0]
        
        if {_text} is not {_expected}:
            delete {-keybindQueue::%{_uuid}%::*}
            wait tick # back on main thread
            kick {_p} due to "Unsupported client modification detected!"
        else:
            send "%{_p}% passed keybind check for: %{_expected}%" to console
            wait 1 tick
            if {_p} is online:
                checkNextKeybind({_p})
                
on join:
    wait 3 seconds
    startKeybindChecks(player)
```
## Scrollable GUI
Based on PacketEventsSK v1.1.1 with SkBee v3.22.1 on Paper v26.1.2

This example makes use of another unintended feature of the minecraft protocol that allows for a scrollable GUI (where the content scrolls with you)
There are multiple ways of doing this but one of the ways is intercepting a `serverbound select bundle item` packet and based of it's data determining in which direction the client scrolled.
Works like this:
1. user scrolls, the mc vanilla client sends `serverbound select bundle item`
2. the server receives the packet and reads it's content (on line 34-36)
3. we evaluate if the user scrolled up or down based on the data (line 68-87)
4. we update the GUI accordingly
```applescript
command blocks:
    trigger:
        openBlocks(player)

on load:
    set {-baseBundle} to a bundle with item flags hide additional tooltip
    add stone, stone, and stone to bundle contents of {-baseBundle}

function openBlocks(p: player, scroll: integer = 0):
    set {_gui} to a new chest inventory with 6 rows named "Blocks"
    set {-blocksGui::prevPlayerScroll::%{_p}'s uuid%} to {_scroll}
    
    set {_skipAmount} to {_scroll} * 9
    set {_slot} to 0

    loop blocks:
        if any:
            loop-iteration <= {_skipAmount}
            type of loop-value is air
        then:
            continue
            
        if {_slot} >= 54:
            stop loop

        set {_item} to {-baseBundle} named proper case "&f%loop-value%"
        set item model of {_item} to "%namespaced key of loop-value%"
        
        set slot {_slot} of {_gui} to {_item}
        add 1 to {_slot}

    open {_gui} to {_p}

on inventory click:
    if name of event-inventory isn't "Blocks":
        stop

    cancel event
    send "You clicked on %name of event-item%"
    
on serverbound select bundle item sync processed:
    if name of inventory of player isn't "Blocks":
        stop

    set {_index} to field selected item index of event-packet
    set {_slotId} to field slot id of event-packet
    
    set {_scroll} to {-blocksGui::prevPlayerScroll::%player's uuid%}
    set {_action} to getScrollAction({-blocksGui::prevScrollIndex::%{_slotId}%}, {_index}, size of bundle contents of {-baseBundle}) 

    if {_action} is "DONE":
        clear {-blocksGui::prevScrollIndex::%{_slotId}%}
        
    else if {_action} is "UP":
        clear {-blocksGui::prevScrollIndex::%{_slotId}%}
        openBlocks(player, {_scroll} + 1)
        
    else if {_action} is "DOWN":
        if {_scroll} > 0:
            clear {-blocksGui::prevScrollIndex::%{_slotId}%}
            openBlocks(player, {_scroll} - 1)
        else:
            set {-blocksGui::prevScrollIndex::%{_slotId}%} to {_index}
            
    else:
        set {-blocksGui::prevScrollIndex::%{_slotId}%} to {_index}

local function getScrollAction(prevIndex: integer, newIndex: integer, maxIndex: integer) :: string:
    if {_newIndex} is -1:
        return "DONE"

    if {_prevIndex} is not set:
        return "UP" if {_newIndex} is {_maxIndex} - 1 else "DOWN"

    if all:
        {_newIndex} is {_maxIndex} - 1
        {_newIndex} is 0
    then:
        return "DOWN"

    if all:
        {_prevIndex} is 0
        {_newIndex} is {_maxIndex} - 1
    then:
        return "UP"

    return "UP" if {_prevIndex} > {_newIndex} else "DOWN"
```