This page lists examples of things you can do with PacketEventsSK. This page is made for you to understand the syntax and ideas of package management, do not just copy paste the listed content.
## Welcome Message
```applescript
on join:
    create new fake text display entity 2 blocks infront of player for player and store it in {_display}:
        set {_content} to mini message from "<rainbow>WELCOME %player's name%"
        set packet display content of the fake entity to {_content}
        set packet display billboard of the fake entity to center
 
    create new fake interaction entity 2 blocks infront of player for player and store it in {_interactable}:
        set packet interaction height of the fake entity to 1
        set packet interaction width of the fake entity to 2
        set {-interactables::%player's uuid%} to packet entity id of the fake entity

    wait 5 seconds

    kill packet entities {_display} and {_interactable}
    clear {-interactables::%player's uuid%}

on interact entity receive netty processed:
   if packet entity id of event-packet is not {-interactables::%player's uuid%}:
      stop

   send "Welcome %player's name%"
```
<img width="600" height="280" alt="image" src="https://github.com/user-attachments/assets/4d795b54-8cc5-40b8-a91c-3dab386e7120" />