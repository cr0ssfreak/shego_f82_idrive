# Shego_f82 iDrive

Windows-Tool für Akzentfarben, Effekte und Figuren auf **BMW NBT Evo mit iDrive 6**. Ausschließlich zu Testzwecken am eigenen Fahrzeug verwenden.

## Download

[Shego_f82 iDrive 1.5.5 für Windows x64](https://github.com/cr0ssfreak/shego_f82_idrive/releases/download/v1.5.5/Shego_f82-iDrive-1.5.5-Windows-x64.exe) · [Release](https://github.com/cr0ssfreak/shego_f82_idrive/releases/tag/v1.5.5)

## So nutzt du das Programm

1. Starte die EXE. Wähle beim ersten Start **Deutsch** oder **English** und lies den Nutzungshinweis.
2. Stelle sicher, dass deine NBT-Evo-Headunit über einen vorhandenen, berechtigten SSH-Zugang erreichbar ist. Klicke auf **Verbinden**. Unter **Einstellungen → Verbindung** kannst du bei Bedarf `IP` oder `IP:Port` eintragen. Das leere Feld nutzt die automatische Suche.
3. Wähle **Akzentfarben**, **Effekte** oder **Figur** und klicke auf **Installieren**. Der Installer prüft zuerst die Fahrzeugdaten. Lies den angezeigten Installationsplan und bestätige ihn, wenn du fortfahren möchtest.
4. Warte auf den Abschluss. Nach der Übertragung und Prüfung kann die Headunit neu starten. Bewahre den Datenordner mit den Sicherungen und Installationsjournalen auf.

Zum Entfernen die gewünschten bereits installierten Funktionen auswählen, auf **Deinstallieren** klicken und den angezeigten Plan bestätigen. Die übrigen Funktionen und ihre Einstellungen bleiben erhalten.

Die .log-Dateien werden direkt neben der gestarteten EXE gespeichert.

## Am Fahrzeug geprüfte Softwarestände

| Softwarestand | Prüfergebnis mit früheren Programmständen |
| --- | --- |
| `NBTevo_R19144I` | Akzentfarben, Effekte und Figur installiert und technisch geprüft. Menüs und Figur nach Neustart zusätzlich im Fahrzeug bedient. |
| `NBTevo_V20153I` | Akzentfarben, Effekte und Figur installiert und nach Neustart technisch geprüft. |

Die Windows-EXE **1.5.5** wurde lokal auf Deutsch und Englisch getestet. Für das enthaltene Fahrzeugpaket **1.0.13** steht ein eigener Fahrzeugtest aus.

Der Installer prüft die tatsächliche Menüstruktur und die benötigten Schnittstellen. Bei Akzentfarben prüft er zusätzlich die Originalgrafiken und Shader. Weitere ID6-Stände können bei bestandener Prüfung kompatibel sein.

## Bibliotheksquellen

[Zugehöriges Quellpaket der Laufzeitbibliotheken](https://github.com/cr0ssfreak/shego_f82_idrive/releases/download/v1.5.5/Shego_f82-iDrive-1.5.5-Bibliotheksquellen.zip) · Die EXE enthält die zum Start benötigte Laufzeit. Hinweise zu den Bibliotheken stehen nach dem ersten Start im entpackten Programmordner in `LIZENZEN.txt`.
