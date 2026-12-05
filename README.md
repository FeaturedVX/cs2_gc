# cs2_gc

> [!CAUTION]
> This project is incomplete and not ready for general use.

In Valve games, the Game Coordinator (GC) is a backend service most notably responsible for matchmaking and inventory management (like loadouts and skins). This project redirects the GC traffic to a custom, in-process implementation, eliminating the need for a separate GC server.

## Features

- **Inventory:** Editing, equipping, case opening, stickers, patches, graffiti, StatTrak, storage units, name tags, music kits and the in-game store
- **Multiplayer:** Lobbies, dedicated servers and a functional server browser
- Steam P2P networking for inventory data
- Live inventory editing via a WebSocket server
- Works without full Steam API emulation

Missing inventory features (trade ups, souvenirs, StatTrak swaps, etc.) are planned. Operation-related features are not currently planned. Matchmaking is not planned, as a proper implementation would require a centralized server, which this project intentionally avoids.

## Installation

- Download [CS2 from Steam](steam://install/730)
- Download latest release.
- Navigate to the game's installation directory
- Back up your existing launcher executables as they'll be overwritten (cs2_gc.exe)
- Extract the contents of the downloaded archive to your game directory, replace the executables when prompted
- Launch the game. If you get the annoying VAC message box, launch the game with the -steam argument


## Configuration

See [csgo_gc/config.txt] for available options.

## Bug reports and support

Report bugs by opening an issue and following the instructions. If the issue doesn't appear to be strictly GC related, verify that it doesn't happen on a clean game (no cs2_gc installed).


## License

[2-Clause BSD](LICENSE)

## Credits
* **Mikko Kokko** - Author
* **Theeto** - Code reused from the predecessor project, unusual loot lists
