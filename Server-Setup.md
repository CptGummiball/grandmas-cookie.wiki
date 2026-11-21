# Dedicated server

The server pack is a separate download for groups; singleplayer is the complete game. Players install the normal
modpack with the CurseForge App; only the server needs the server pack.

## What you need

- Java 21 or newer and about **6 GB** of RAM for the server (more for big factories).
- The server pack `GrandmasCookie-server-<version>.zip` from the pack's CurseForge page (Files tab, the server pack of
  the release). Server and players must use the same pack version.

## Install

1. Unpack the server pack into an empty folder.
2. Run the setup: `setup.bat` on Windows, `./setup.sh` on Linux/macOS (`-Memory 8G` / `--memory 8G` sets the RAM).
   It downloads the official NeoForge installer, checks its checksum and installs the server. It never overwrites
   your `server.properties`, `eula.txt` or memory settings, and you can run it again at any time.
3. **Download two mods yourself.** Their authors do not allow re-uploads, so the server pack cannot contain them. The
   setup names them and their download pages; put the files into the `mods` folder exactly as downloaded:

   | Mod | File | Download |
   |---|---|---|
   | Easy NPC | `easy_npc_bundle-neoforge-1.21.1-7.20.0.jar` | https://www.curseforge.com/minecraft/mc-mods/easy-npc/files/9688487 |
   | Pantrywork | `pantrywork-0.9.0.jar` | https://www.curseforge.com/minecraft/mc-mods/pantrywork/files/9448104 |

   The list is also in `manual-mods.txt` in the server pack. Run the setup again afterwards: it checks both files
   (it warns if a file is not the expected version) and then reports "Setup finished".
4. Read the Minecraft EULA (https://aka.ms/MinecraftEULA). Only you can accept it: set `eula=true` in `eula.txt`.
5. Adjust `server.properties` if you like.
6. Start with `start.bat` or `./start.sh`, stop with the console command `stop`. The start refuses to run while one of
   the two mods is missing and tells you which one.

## Update to a new version

1. Stop the server and back up the whole folder (at least the `world` folder).
2. Move the old `mods`, `kubejs` and `moonlight-global-datapacks` folders out of the way, so no old files stay behind.
3. Unpack the new server pack into the folder. It replaces the pack's own files; your world, `server.properties`,
   `eula.txt`, memory settings and `config/oma_core/fair_play.properties` are not part of the pack and stay.
4. Run the setup again. It installs a new NeoForge version if the pack needs one and lists the two mods again: put
   the old files back if the names are unchanged, otherwise download the new ones.

## Grandma and operator commands

Grandma's cottage is built on the first start of a **new** world. In an existing world nothing is built over your
buildings; an operator can place the cottage with `/oma house place`.

Operator commands: `/oma house info`, `/oma repair` (brings Grandma and her drawer back if something went wrong) and
`/oma grandma book <player>`. The fair-play setting lock can be switched off for the server in
`config/oma_core/fair_play.properties`. All details: `README.md` in the server pack.
