# Dedicated server

The server pack is a separate download for groups; singleplayer is the complete game.

1. Java 21 or newer and about **6 GB** of RAM for the server (more for big factories).
2. Unpack the server pack into an empty folder and run the setup: `setup.bat` on Windows, `./setup.sh` on
   Linux/macOS (`-Memory 8G` / `--memory 8G` sets the RAM). It downloads the official NeoForge installer, checks its
   checksum and installs the server. It never overwrites your `server.properties`, `eula.txt` or memory settings.
3. Read the Minecraft EULA (https://aka.ms/MinecraftEULA). Only you can accept it: set `eula=true` in `eula.txt`.
4. Start with `start.bat` or `./start.sh`, stop with the console command `stop`.

Grandma's cottage is built on the first start of a **new** world. In an existing world nothing is built over your
buildings; an operator can place the cottage with `/oma house place`.

Operator commands: `/oma house info`, `/oma repair` (brings Grandma and her drawer back if something went wrong) and
`/oma grandma book <player>`. The fair-play setting lock can be switched off for the server in
`config/oma_core/fair_play.properties`. All details: `server/README.md` in the server pack.
