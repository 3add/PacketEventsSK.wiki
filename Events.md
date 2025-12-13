Packets sent and received by the server can be listened to using packet events.
## Listening
### Client Bound Packets
Client bound packets are packets that are sent to a connected client. You can listen to them like the examples below.
```nginx
on packet interact entity packet receive netty processed:
    cancel packet
```
### Server Bound Packets
Server bound packets are packets that are sent to the server from the client. You can listen to them like the examples below.
```nginx
on packet chunk data packet send netty processed:
    cancel packet
```
## Processing
Packets can be processed on 3 different type of threads.
### Netty Threads
Netty Threads are the same threads process all packets (sent or received), only on these threads can you cancel or modify the packets. This is because the packets would've otherwise already been processed by the server and thus you can't cancel/modify them. Netty processing should never take too long, otherwise your players' ping will skyrocket (because packets aren't being processed fast enough).
### Async Threads
Async threads are an asynchronous thread relative to the main server thread which minecraft operates on. These are useful for heavy computations because we don't want to lag out the main thread.
### The Sync Thread
The Sync thread is the main minecraft thread, it's the same thread the majority of minecraft runs on. Sync processing should also not take very long, otherwise your server will lag out.

**NOTE: Minecraft is mostly NOT thread safe and thus you can only access minecraft related things if the packet is processed on the sync thread. This also means you cannot first check minecraft things and then cancel/alter the packet**