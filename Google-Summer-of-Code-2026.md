We've applied for GSoC 2026. This page contains ideas for it.
Besides rewards from Google (if accepted), we're also offering project tokens if goals are met.

### Online Multiplayer
This is one of the project's main bottlenecks, as it only offers Hotseat mode right now. We had this feature almost working a few years back, but it was never released officially due to a bug that was causing creature moves to desyncronize when a movement related ability was being used. We're dropping Nakama multiplayer engine, which was only used for the lobby part, as the gameplay itself is peer-to-peer (1vs1 or 2vs2). We'll go for Google's OpenMatch or have our own implementation; AI tools like Copilot or Claude can be used in the process to generate parts of the code.

See issue [#2632](https://github.com/FreezingMoon/AncientBeast/issues/2632)

### Versus bots
Currently the game is Hotseat mode only, meaning you can play against someone that's at the same machine, unless using RDC (remote desktop connection) and taking turns while sharing keyboard and/or mouse. It would be great to allow players to match against decent bots in order to learn the game before ideally going online later on.

See issue [#542](https://github.com/FreezingMoon/AncientBeast/issues/542)

### Playable Units 
The first unit set is designed overall, having a raster of 49 units (7 realms x 7 unit levels), though they're not all currently playable. Each new major release we're looking to implement, test and refine at least 3 new units, allowing for even more potential strategies and fun. Each playable unit has a passive ability, a basic attack, an advanced ability and an ultimate one.
For GSOC, we could have 3 new playable units implemented, tested and refined, within deadline period.

See issues [#1007](https://github.com/FreezingMoon/AncientBeast/issues/1007) - [#460](https://github.com/FreezingMoon/AncientBeast/issues/460) 
- [#625](https://github.com/FreezingMoon/AncientBeast/issues/625)

### Demo Mode
If the game is idle for a while, it could load and auto-play specific demos until there's user input or demo finishes, similar to how arcade games used to showcase gameplay. This would require state management implementation, which should help with instantly loading saved games, without having to wait for all the moves to happen first.

See issue [#1218](https://github.com/FreezingMoon/AncientBeast/issues/1218)

### Web Inception 
Currently the game is embedded in the official website (and many others, like online arcades). Eventually want the have the official website (https://AncientBeast.com) to point to the game directly, while the game would include most of the website's functionality within itself. We can adopt a [framework](https://github.com/FreezingMoon/AncientBeast/discussions/2388) and have some of the game views make use of it as well. This will also allow for easier integration of a marketplace given time.

See discussion [#2388](https://github.com/FreezingMoon/AncientBeast/discussions/2388)