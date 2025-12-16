This page lists examples of things you can do with PacketEventsSK. This page is made for you to understand the syntax and ideas of package management, do not just copy paste the listed content.
## Welcome Message
```applescript
on join:
    create new fake text display entity 2 blocks infront of player for player and store it in {_display}:
        set {_content} to mini message from "<rainbow>WELCOME %player's name%"
        set packet display content of the fake entity to {_content}
        set packet display billboard of the fake entity to center
 
    create new fake interaction 2 blocks infront of player for player and store it in {_interactable}:
        set packet interaction height of the fake entity to 1
        set packet interaction width of the fake entity to 2
        set {-interactables::%player's uuid%} to packet entity id of the fake entity

    wait 5 seconds

    kill {_display} and {_interactable}

on entity interact receive netty processed:
   if packet entity id of packet is not {-interactables::%player's uuid%}:
       stop

   send "Welcome %player's name%"
```
<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/37f27648-dbfc-43d3-844c-7cffc6b1e721" />