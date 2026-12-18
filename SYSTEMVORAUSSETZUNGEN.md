# Läuft Pac Cat auf meinem Windows-PC?

**Pac Cat 1 – Gartenwege · Version 1.0.0.0**  
Diese Angaben gelten für die Spielerausgabe mit zwölf Gartenleveln. Die private Winterzauber-Vorschau ist darin nicht enthalten.

**Windows 11 auf einem üblichen Intel- oder AMD-PC mit 64 Bit erfüllt voraussichtlich die Windows-Voraussetzungen.** Ein Testlauf unter Windows 11 steht noch aus. Unter Windows 10 haben wir die Spielerausgabe technisch geprüft.

## Welches Windows habe ich?

Öffne mit **Windows-Taste + I** die Einstellungen und wähle **System → Info**. Unter „Windows-Spezifikationen“ findest du Edition und Version. Unter „Gerätespezifikationen“ steht der Systemtyp.

| Dein System | Was das für dich bedeutet |
| --- | --- |
| Windows 11 Home oder Pro, x64 | Die benötigte .NET-Laufzeit ist enthalten. Ein Praxistest mit Gartenwege ist noch offen. |
| Windows 10 Pro 22H2, x64 | Hier lief der unten beschriebene Funktionstest. Der [reguläre Windows-10-Support](https://support.microsoft.com/de-de/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025) endete am 14. Oktober 2025. |
| Windows im S-Modus | Pac Cat wird außerhalb des Microsoft Store bereitgestellt. Im [S-Modus](https://support.microsoft.com/de-de/windows/experience/platform-variants/windows-10-and-windows-11-in-s-mode-faq) lässt sich diese Ausgabe nicht ausführen. Das gilt auch für die portable Fassung. |
| Windows 10 N oder 11 N | Für den Ton können Windows-Medienfunktionen fehlen. Microsoft erklärt das [Media Feature Pack für Windows N](https://support.microsoft.com/de-de/windows/experience/platform-variants/media-feature-pack-for-windows-n). |
| Windows auf ARM, 32-Bit-Windows oder ältere Windows-Versionen | Für diese Systeme haben wir keinen Funktionsnachweis. |

## Was braucht das Spiel?

- **Microsoft .NET Framework 4.8 oder 4.8.1.** Windows 11 enthält laut [Microsoft](https://learn.microsoft.com/en-us/dotnet/framework/install/on-windows-10) seit Version 22H2 bereits 4.8.1. Ein Entwicklungswerkzeug oder ein .NET SDK brauchst du nicht.
- **Eine Tastatur und einen passenden Grafiktreiber** für die Darstellung der Spielwelt. Verlässliche Mindestwerte für Prozessor, Arbeitsspeicher und Grafikkarte haben wir noch nicht ermittelt.
- **Platz für Spiel und Spielstände.** Der entpackte Spielordner belegt rund 119 MB. Beim Entpacken kommen rund 117 MB für die ZIP-Datei hinzu. Für Spielstände und Töne braucht das Spiel Schreibzugriff im eigenen Windows-Benutzerprofil.
- **Zum Spielen ist keine Internetverbindung erforderlich.** Auch beim Start vom USB-Stick bleiben die Spielstände im Benutzerprofil des jeweiligen PCs.

## Was haben wir geprüft?

Auf Windows 10 Pro 22H2 (64 Bit) mit .NET Framework 4.8.1 hat ein automatischer Test die installierte Gartenwege-Datei mit getrennten Testdaten geladen. Das Menü öffnete sich, alle zwölf Level ließen sich initialisieren und in Level 1 gelang der Wechsel zwischen Vogelperspektive, Verfolger und Katzenaugen. Die installierte Programmdatei stimmt per SHA-256 mit dem Freigabepaket überein.

Der Test umfasst keinen vollständigen Spieldurchlauf. Für Windows 11 wollen wir Setup und portable Ausgabe, Film und Ton, die drei Kameras sowie Speichern und Fortsetzen nach einem Neustart praktisch prüfen.

## Wie bekomme ich das Spiel?

Michael gibt das Spiel persönlich auf Anfrage frei. Die öffentliche GitHub-Seite enthält Bilder und Informationen. Spiel und Setup sind unsigniert. Falls Windows eine Warnung meldet, bitte bei Michael nachfragen und die Schutzfunktionen eingeschaltet lassen.

**[Spielzugang anfragen](SPIELZUGANG.md)** · [Spielanleitung](ANLEITUNG.md) · [Zur Startseite](README.md)
