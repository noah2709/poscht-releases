<p align="center">
  <img src="src-tauri/app-icon.png" width="96" alt="Poscht">
</p>

<h1 align="center">Poscht</h1>

<p align="center">Ein schlichter, datenschutzfreundlicher E-Mail-Client mit Kalender und Erinnerungen für Windows.<br>Gebaut mit Tauri 2, Rust und React.</p>

---

## Was Poscht kann

- **Mail:** Gmail und beliebige IMAP-Konten, mehrere Konten gleichzeitig, Vorschau für Anhänge, Entwürfe, später senden
- **Betrugserkennung:** prüft Absender, Links und Text auf deinem Computer und warnt vor verdächtigen Mails
- **Datenschutz:** Skripte in Mails laufen nie, externe Bilder sind abschaltbar, lokale Daten sind verschlüsselt
- **Kalender und Erinnerungen:** Termine mit Einladungen, abonnierte Kalender (Outlook, Google, iCloud) und Checklisten

## Installieren

Voraussetzung: Windows 10 oder 11 (64 Bit).

1. Unter [Releases](https://github.com/noah2709/poscht-releases/releases/latest) die Datei `Poscht_…_x64-setup.exe` herunterladen und starten.
2. Windows meldet beim ersten Start «Unbekannter Herausgeber», weil der Installer kein Windows-Zertifikat hat.
   Wähle «Weitere Informationen» und dann «Trotzdem ausführen».

Wer sichergehen will, vergleicht vorher die Prüfsumme mit der `.sha256`-Datei des Releases:

```powershell
Get-FileHash .\Poscht_*_x64-setup.exe
```

## Updates

Ab Version 1.2.0 sucht Poscht selbst nach Updates: beim Start, alle sechs Stunden und unter *Einstellungen → Info*.
Ältere Versionen müssen einmal von Hand aktualisiert werden.

Jedes Update ist signiert. Poscht installiert nur, was zu seinem eingebauten Schlüssel passt.

## Zu diesem Repository

Hier liegen nur die fertigen Versionen, nicht der Quellcode. Die Dateien `latest.json` und `.sig` in den Releases braucht
Poscht für die Updates, du musst sie nicht herunterladen.
