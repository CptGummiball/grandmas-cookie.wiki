# Dedizierter Server

Das Serverpaket ist ein eigener Download für Gruppen; der Einzelspieler ist das vollständige Spiel. Die Spielerinnen
und Spieler installieren das normale Modpack mit der CurseForge-App; nur der Server braucht das Serverpaket.

## Was du brauchst

- Java 21 oder neuer und etwa **6 GB** Arbeitsspeicher für den Server (mehr für große Fabriken).
- Das Serverpaket `GrandmasCookie-server-<version>.zip` von der CurseForge-Seite des Packs (Reiter „Files“, das
  Serverpaket der jeweiligen Version). Server und Spieler brauchen dieselbe Pack-Version.

## Installation

1. Entpack das Serverpaket in einen leeren Ordner.
2. Starte das Setup: `setup.bat` unter Windows, `./setup.sh` unter Linux/macOS (`-Memory 8G` / `--memory 8G` legt den
   Arbeitsspeicher fest). Es lädt den offiziellen NeoForge-Installer herunter, prüft seine Prüfsumme und installiert
   den Server. Deine `server.properties`, deine `eula.txt` und deine Speichereinstellungen überschreibt es nie, und
   du kannst es jederzeit erneut starten.
3. **Lade zwei Mods selbst herunter.** Ihre Autoren erlauben keine Weitergabe, deshalb kann das Serverpaket sie nicht
   enthalten. Das Setup nennt sie samt Download-Seite; leg die Dateien unverändert in den Ordner `mods`:

   | Mod | Datei | Download |
   |---|---|---|
   | Easy NPC | `easy_npc_bundle-neoforge-1.21.1-7.20.0.jar` | https://www.curseforge.com/minecraft/mc-mods/easy-npc/files/9688487 |
   | Pantrywork | `pantrywork-0.9.0.jar` | https://www.curseforge.com/minecraft/mc-mods/pantrywork/files/9448104 |

   Die Liste steht auch in der `manual-mods.txt` im Serverpaket. Starte danach das Setup noch einmal: Es prüft beide
   Dateien (und warnt, wenn eine nicht die erwartete Version ist) und meldet dann „Einrichtung fertig“.
4. Lies die Minecraft-EULA (https://aka.ms/MinecraftEULA). Akzeptieren kannst nur du sie: Setz `eula=true` in der
   `eula.txt`.
5. Pass bei Bedarf die `server.properties` an.
6. Starte mit `start.bat` oder `./start.sh` und stoppe mit dem Konsolenbefehl `stop`. Solange eine der beiden Mods
   fehlt, startet der Server nicht und sagt dir, welche es ist.

## Auf eine neue Version aktualisieren

1. Stopp den Server und sichere den ganzen Ordner (mindestens den Ordner `world`).
2. Verschieb die alten Ordner `mods`, `kubejs` und `moonlight-global-datapacks`, damit keine alten Dateien
   zurückbleiben.
3. Entpack das neue Serverpaket in den Ordner. Es ersetzt die eigenen Dateien des Packs; deine Welt, die
   `server.properties`, die `eula.txt`, die Speichereinstellungen und `config/oma_core/fair_play.properties` gehören
   nicht zum Paket und bleiben erhalten.
4. Starte das Setup erneut. Es installiert bei Bedarf eine neue NeoForge-Version und nennt wieder die beiden Mods:
   Leg die alten Dateien zurück, wenn die Namen gleich geblieben sind, sonst lade die neuen herunter.

## Oma und Operator-Befehle

Omas Häuschen wird beim ersten Start einer **neuen** Welt gebaut. In einer bestehenden Welt wird nichts über deine
Bauwerke gebaut; ein Operator kann das Häuschen mit `/oma house place` setzen.

Operator-Befehle: `/oma house info`, `/oma repair` (holt Oma und ihre Schublade zurück, falls etwas schiefgelaufen
ist) und `/oma grandma book <player>`. Die Fair-Play-Einstellungssperre lässt sich für den Server in
`config/oma_core/fair_play.properties` abschalten. Alle Details stehen in der `README.md` im Serverpaket.
