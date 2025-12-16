This page lists examples of things you can do with PacketEventsSK. This page is made for you to understand the syntax and ideas of package management, do not just copy paste the listed content.
## Welcome Message
```applescript
on join:
    create new fake text display entity 2 blocks infront of player for player:
        set {_content} to mini message from "<rainbow>WELCOME %player's name%"
        set packet display content of the fake entity to {_content}
        set packet display billboard of the fake entity to center

        wait 5 seconds

        kill the fake entity
```
<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/37f27648-dbfc-43d3-844c-7cffc6b1e721" />