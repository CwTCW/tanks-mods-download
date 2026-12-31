# Tanks: The Crusades – Mods

Hier liegen nur die fertigen Mods und Klassen für unsere Runden. Sie laufen mit Tanks 1.6.x.

## Einmalig einrichten
1. [updater.jar herunterladen](https://github.com/CwTCW/tanks-mods-download/releases/latest/download/updater.jar)
2. Tanks einmal starten und wieder beenden.
3. Die Datei in den Ordner `extensions` legen:
   - **Windows:** `Win + R` drücken, `%USERPROFILE%\.tanks\extensions` eingeben, Enter
   - **Mac:** im Finder `Cmd + Shift + G` drücken, `~/.tanks/extensions` eingeben, Enter
4. Nur wenn du noch nie Mods hattest: eine Ebene höher in `.tanks` die Datei `options.txt` öffnen und `enable_extensions=false` auf `enable_extensions=true` ändern.
5. Tanks starten und im Hauptmenü warten, bis **„Quit to update“** erscheint. Draufklicken und Tanks neu starten.

Alte Versionen der Mods musst du nicht löschen, das macht der Updater.

## Danach
Beim Start lädt der Updater neue Versionen von selbst. Erscheint **„Quit to update“**, einmal beenden und neu starten.

- Andere Mods, die nicht von hier sind, bleiben unberührt.
- Hast du eine Klasse selbst geändert und es kommt eine neue Version davon, liegt deine Fassung danach in `.tanks/updater/my-classes`.
- Klappt etwas nicht, steht der Grund meistens in `.tanks/updater/log.txt`.
