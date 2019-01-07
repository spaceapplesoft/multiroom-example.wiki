# Multiroom Example

ℹ️  If you think there's something missing in documentation or if there are topics you want me to cover in more detail, please let me know and I'll update it - your feedback helps me to improve this document :)

ℹ️ If you're unfamiliar with Easy Packets, it's probably a good idea to take a quick look at it's documentation.

## What is this?

Multiroom Example is a Unity asset which serves as an example on how to use UNET to create multiple game rooms in a single UNET server. It's not meant to be a complete project, but more like a learning resource to get you inspired or help you increase your knowledge of networking with UNET.

What's included in the package?
* [Easy Packets](https://assetstore.unity.com/packages/tools/network/easy-unet-packets-109191) asset - it makes working with UNET more convenient
* Simple PvP game with:
  * Deathmatch mode (with room's browser)
  * One Vs One mode
  * Last survivor (royale) mode
* Performance test

## Why Multi-room setup?

The main reason why I use multi-room setup on my games is to keep initial costs of maintenance (hosting) as small as possible.

As a hobbyist, I don't want to spend hundreds of dollars on server hosting and hundreds of hours on development. What I want is to spend a few days on a game prototype, and host it as cheaply as possible (5$ a month). If my game is simple and doesn't rely heavily on physics, with this setup, I can have up to **500 concurrent** players on a **5$/month** VPS. 

What about growth? If any of my games manage to reach 500 concurrent users, I can upgrade the VPS to 10$/month plan. If I'd somehow reach 1000 concurrent users, it wouldn't be difficult to open new region-based servers. And with 1k+ concurrent users, it wouldn't be a problem to afford better servers.

It makes development faster and easier because you don't have to worry about master servers and synchronization between different servers. It's extremely optimal for small games because there's no overhead of running multiple unity instances, and overall, for a hobbyist or an indie developer, it's a lot more pleasurable to work with.

What is the multi-room setup good for?
* Arena-type PvP games
* One vs One games

### What are the limitations?
Every game server room will be created on a single unity instance. So if your game uses large-scale terrains, it's not a good idea to have many of those on a single server. In the same way, if you have many rooms that rely heavily on physics - it will bottle-neck the server. It's possible to go around these issues by not loading terrains on server (only on client), and running physics on client instead of server, but you'll have to decide how important it is to your game.

## Launching The Example

1. Make a build with `SpaceApple/Multiroom.PvP/Scenes/Multiroom.PvP` scene.
2. Run the build and hit **LAN Host** button ![](https://i.imgur.com/HAicUOB.png)
3. Run other builds and hit **LAN CLIENT** button ![](https://i.imgur.com/18FPhqe.png)
4. Try out the game on various modes

Controls: **WASD** - movement, press/release **spacebar** to shoot.

## Structure of the project

![](https://i.imgur.com/XdAOReC.png)

Multiroom example assets can be found in two folders:
* Multiroom.**Minimal** - very minimal example, which could hardly be called a game.
* Multiroom.**PvP** - PvP game example, which includes 3 game modes

I've included the minimal example so that it would be easier to understand how multi-room setup works. This way you don't have to go through all of the game-specific code just to see how the rooms are instantiated.

## Minimal example explained

Scene for minimal examle: `SpaceApple/Multiroom.Minimal/Scenes/Multiroom.Minimal`

You'll find descriptions of various methods and classes in code comments.

In minimal example, players are only allowed to walk around. Too keep the example simplified, rooms are not destroyed when players leave.

Here's a basic overview of how the minimal example works:
1. Client connects to server and automatically requests to join a room
2. Server creates the room or finds an existing one which is not full
3. Server spawns a character for the player
4. Client gets a response with room position
5. Client locally instantiates the room at the give position

`ClientController` script sends a request to server to join a room, and instantiates a room on the response.
`MiniGameServer` handles the request from client to join game
`RoomPositioner` script allocates space for each new room

Players are separated from each other with the help of `RoomProximityChecker` script. It should be added to every game object which is spawned in a room and the `RoomProximityChecker.CurrentRoom` field has to be set manually, just after spawning the game object.

## PvP example explained

Most of the client code is contained in the `PvpUi` script.
Most of the server code is contained in the `PvpGameServer` script. 

This example works a lot like the Minimal example, but it does a bit more "stuff" to make the game more interactive and to show you how various things can be achieved.

Here's a basic flow of events:
1. Client clicks on "One vs One" and sends a request to join or create a OneVsOne room (`PvpUi.OnOneOnOneClick` is called)
2. `PvpGameServer` script handles the request in the `HandleJoinOneVsOne` method. It either creates a new room or finds an existing one which is not full.
3. Player is added to the room, and gets response with room position and room id
4. Player uses that response to instantiate the room  (`PvpUi.CreateRoomFromResponse` method)

In PvP scene, there are 3 different room examples:
![](https://i.imgur.com/YtqfPcw.png)

Each room object has 3 main scripts:
* GameRoom - handles general room-related stuff (Rebuilding observers, adding / removing players / trigerring events)
* [...]Server - handles server-side room logic, extends `PvpServerRoomController`
* [...]Client - handles client-side room logic, extends `PvpClientRoomController`

### What happens on client

[...]Client scripts have basic functionality which is triggered on client, when client instantiates a room. It's used to move camera to the room and to hide/display various UI elements on client.

When a room is instantiated on client, [...]Client.OnInstantiated() is called. In case of one vs one game -  `OneVsOneRoomClient.OnInstantiated()` will be called.

### What happens on server

Server-side script extends `PvpServerRoomController`, which contains methods that are rausable in all of the modes. For example, `SpawnPlayer` method is here so that we don't need to rewrite it in all of the other modes.

When a room is created on server, `PvpServerRoomController.OnRoomCreated` is called. It subscribes to basic events, and triggers appropriate methods:
* `OnPlayerAdded`
* `OnPlayerRemoved` 
* `OnObjectDestroyed` 

You can see how each mode is implemented in scripts:
* `OneVsOneRoomServer`
* `RoyaleRoomServer`
* `DeathmatchRoomServer`

