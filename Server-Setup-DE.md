# Dedizierter Server

Das Serverpaket ist ein eigener Download für Gruppen; der Einzelspieler ist das vollständige Spiel.

1. Du brauchst Java 21 oder neuer und etwa **6 GB** Arbeitsspeicher für den Server (mehr für große Fabriken).
2. Entpack das Serverpaket in einen leeren Ordner und starte das Setup: `setup.bat` unter Windows, `./setup.sh` unter
   Linux/macOS (`-Memory 8G` / `--memory 8G` legt den Arbeitsspeicher fest). Es lädt den offiziellen
   NeoForge-Installer herunter, prüft seine Prüfsumme und installiert den Server. Deine `server.properties`, deine
   `eula.txt` und deine Speichereinstellungen überschreibt es nie.
3. Lies die Minecraft-EULA (https://aka.ms/MinecraftEULA). Akzeptieren kannst nur du sie: Setz `eula=true` in der
   `eula.txt`.
4. Starte mit `start.bat` oder `./start.sh` und stoppe mit dem Konsolenbefehl `stop`.

Omas Häuschen wird beim ersten Start einer **neuen** Welt gebaut. In einer bestehenden Welt wird nichts über deine
Bauwerke gebaut; ein Operator kann das Häuschen mit `/oma house place` setzen.

Operator-Befehle: `/oma house info`, `/oma repair` (holt Oma und ihre Schublade zurück, falls etwas schiefgelaufen
ist) und `/oma grandma book <player>`. Die Fair-Play-Einstellungssperre lässt sich für den Server in
`config/oma_core/fair_play.properties` abschalten. Alle Details stehen in `server/README.md` im Serverpaket.
