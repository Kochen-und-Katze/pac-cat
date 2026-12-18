# Gartenwege 1.0.0.0 spielen

## Starten

**Diese Anleitung gilt nach persönlicher Freigabe.** Zuerst den [Spielzugang per E-Mail anfragen](SPIELZUGANG.md). Die Spielpakete sind nicht mehr öffentlich herunterladbar.

Nach Erhalt deiner freigegebenen Ausgabe:

1. **Setup:** Die persönlich erhaltene Datei öffnen und dem deutschen Assistenten folgen. Er installiert für den aktuellen Windows-Benutzer, legt einen Startmenüeintrag an und bietet eine Desktopverknüpfung an. Anschließend **Pac Cat – Gartenwege** starten.
2. **ZIP:** Rechtsklick → **Alle extrahieren**. Im entpackten Ordner **Pac-Cat.exe** doppelklicken.
3. **USB:** Das USB-ZIP entpacken und den gesamten Spielordner auf den Stick kopieren. Dort **Pac-Cat.exe** starten. Alle fünf Dateien zusammenlassen.

Gartenwege benötigt .NET Framework 4.8 oder 4.8.1. Den aktuellen Prüfstand für Windows 10 und 11 findest du unter [Systemvoraussetzungen](SYSTEMVORAUSSETZUNGEN.md). Das Setup meldet eine fehlende Laufzeit, lädt sie aber nicht automatisch nach. Ein modernes .NET-SDK ersetzt das .NET Framework nicht. Spiel und Setup sind unsigniert; Windows kann deshalb Warnungen anzeigen.

## Im Spiel

Spielstand auswählen, **Gartenwege** öffnen und das Abenteuer beginnen oder einen vorhandenen Fortschritt fortsetzen. Die Einleitungsfilme führen durch die Geschichte. Sammle die angezeigten Gegenstände und beachte die jeweilige Levelaufgabe.

| Taste | Funktion |
| --- | --- |
| Pfeiltasten | Katze bewegen; in 3D vorwärts/rückwärts und drehen. |
| C | Zwischen Draufsicht, Verfolger und Katzenaugen wechseln. |
| M | Ton ein- oder ausschalten. |
| Esc | Spielmenü/Pause. |

Weitere Hinweise und Einstellungen stehen im Spiel. Die Tiere und besonderen Sammelaufgaben werden über die Level eingeführt; nicht alle erscheinen gleichzeitig im ersten Level.

**Ein neues Abenteuer ersetzt nach Bestätigung den Fortsetzungspunkt des ausgewählten Spielstands.** Zum Weiterspielen eines begonnenen Abenteuers die Fortsetzen-Funktion verwenden.

## Spielstände sichern und auf einen anderen PC mitnehmen

Spielstände und Einstellungen liegen im Benutzerprofil, nicht im Spielordner. Installierte und portable Gartenwege-Ausgabe teilen auf demselben PC unter demselben Windows-Benutzer denselben Speicherbereich; Entwicklerprofile bleiben getrennt.

Zum Sichern das Spiel schließen, **Windows-Taste + R** drücken und eingeben:

```text
%LOCALAPPDATA%\PacCat1\Spieler\saves
```

Den Unterordner `c44651a85a85477790322f2469e4ea3c` vollständig sichern. Zum Übertragen auf dem zweiten PC dortige Spielstände zuerst separat sichern und anschließend den vollständigen Ordner am selben Speicherort ablegen. Das Spiel auf beiden PCs geschlossen halten. Ein USB-Stick überträgt diesen Ordner nicht automatisch.

## Spätere Aktualisierungen

Vor einem Update Spiel schließen und Spielstände sichern. Ein neueres Setup ersetzt die Programmdateien; normale Updates und normale Deinstallation sollen die persönlichen Spielstände erhalten. Bei der portablen Ausgabe eine neue Version vollständig in einen eigenen Ordner entpacken. Keine alten und neuen Programmdateien mischen.

Es gibt kein automatisches Update. Die unveränderte Ausgabe 1.0.0.0 erhält durch die Aktualisierung dieser GitHub-Seite keine neuen Spielinhalte.

## Auf einem zweiten PC ausprobieren

Der unabhängige Zweit-PC-Test bleibt offen. Bitte dort Start/Installation, Verknüpfung, Gartenwege-Auswahl, Einleitungsfilm, Ton, alle drei Kameras sowie Speichern und Fortsetzen prüfen. Update und Deinstallation erst mit gesichertem Spielstand testen. Probleme mit Version, Windows-Version und Schritten zum Nachstellen [melden](https://github.com/Kochen-und-Katze/pac-cat/issues/new).

[Zur Startseite](README.md) · [Entwicklungsstand](ENTWICKLUNG.md)
