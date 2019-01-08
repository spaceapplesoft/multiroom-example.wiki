# Multiroom PvP example

ℹ️  If you think there's something missing in documentation or if there are topics you want me to cover in more detail, please let me know and I'll update it - your feedback helps me to improve this document :)

ℹ️ If you're unfamiliar with Easy Packets, it's probably a good idea to take a quick look at its documentation. You'll find it in `SpaceApple` directory

## What is this?

Multiroom PvP is a Unity asset which serves as an example on how to use UNET to create multiple game rooms in a single UNET server. It's not meant to be a complete project, but more like a learning resource to get you inspired or help you increase your knowledge of networking with UNET. For this reason, it was decided not to add a bunch of fancy effects and game modes, and just focus on the core functionality.

What's included in the package?
* Simple PvP game 
* [Easy Packets](https://assetstore.unity.com/packages/tools/network/easy-unet-packets-109191) asset - to make working with UNET more convenient

## Why Multi-room setup?

The main reason why I use the multi-room setup on my games is to keep initial costs of maintenance (hosting) as small as possible.

As a hobbyist, I don't want to spend hundreds of dollars on server hosting and hundreds of hours on development. What I want is to spend a few days on a game prototype, and host it as cheaply as possible (~5$ a month). If my game is simple and doesn't rely heavily on physics, with this setup, I can have up to **500 concurrent** players on a **5$/month** VPS. 

What about growth? If any of my games manage to reach 500 concurrent users, I can upgrade the VPS to 10$/month plan. If I'd somehow reach 1000 concurrent users, it wouldn't be difficult to open new region-based servers. And with 1k+ concurrent users, it wouldn't be a problem to afford better servers.

It makes development faster and easier because you don't have to worry about master servers and synchronization between different servers. It's very optimal for small games because there's no overhead of running multiple unity instances, and overall, for a hobbyist or an indie developer, it's a lot more pleasurable to work with.

What is the multi-room setup good for?
* Arena-type PvP games (or what's frequently refered to "IO" (I'll probably burn in hell for this) games)
* One vs One games

### What are the limitations of this approach?

Every game server room will be created on a single unity instance. So if your game uses large-scale terrains, it's not a good idea to have many of those on a single server. In the same way, if you have many rooms that rely heavily on physics - it will bottle-neck the server. It's possible to go around these issues by not loading terrains on server (only on client), and running physics on client instead of server, but you'll have to decide how important it is to your game.

## Launching The Example

1. Make a build with `SpaceApple/Multiroom.PvP/Scenes/Multiroom.PvP` scene.
2. Run the build and hit **LAN Host** button ![](https://i.imgur.com/HAicUOB.png)
3. Run other builds and hit **LAN CLIENT** button ![](https://i.imgur.com/18FPhqe.png)

Controls: **WASD** - movement, press/release **spacebar** to shoot.

## Structure of the project

![](https://i.imgur.com/pAr3aA4.png)

* `SpaceApple/Multiroom.PvP` - contains all of the Multiroom example filed
* All the other folders - are part of the Easy Packets asset. It has separate documentation with more information. 

## Overview of basic principles

As most of the multiplayer games, this example consists of two main parts: server and client. For the example to work properly, there has to be one Unity instance running as a server, and other instances - as clients.

1. When "Play" button is clicked, a request is sent to the server. This request is handled in `PvpGameServer.HandlePlayRequest`. 
2. Game server then uses the room template and instantiates (duplicates) it. A player is added to that room, and responds to clients request with a position of the room. 
3. Client retrieves the position of the room where he should be playing, and also instantiates a copy of the room at the same position. This way, both client and server has a room created at the same position, so their versions of the game and colliders match.
4. When client instantiates a room, it sends a notification to server, to let it know that client is ready to play (this is useful in case you need to load more stuff in the room and it takes a bit longer)

Players are separated from each other by the `RoomProximityChecker` checker, so every object that you spawn in the room needs to have this script attached.

⚠️ When an object (with NetworkBehaviour) is spawned, it should set the `RoomProximityChecker.CurrentRoom` as soon as possible. You'll see that in `PvpModeController.SpawnPlayer` method it is invoked right after instantiating the player. 

## Is it possible to have multiple room templates?

Yes. There are many ways to do it. The most straightforward approach would be to change the `PvpGameServer.HandlePlayRequest` method to use different templates, or you could send a different message (with different OpCode) and handle it separately (which is a cleaner approach).

## Is it possible to have different game modes?

Yes. You could copy the `PvpModeController`, make changes and add it to another template, or replace it in the main room template.

Or you could do write your own controller from scratch. Check out the `PvpModeController` to see how some of the events are handled and how the game is started. It's possible to make all types of game modes.


