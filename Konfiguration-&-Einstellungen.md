# Konfiguration & Einstellungen

Diese Seite erklärt alle Konfigurationsmöglichkeiten der Arbeitszeiterfassungs-App.

## Zugriff auf Einstellungen
- Klicken Sie auf das Zahnrad-Symbol (⚙️) in der unteren rechten Ecke
- Alle Einstellungen werden automatisch gespeichert
- Änderungen werden sofort wirksam
- Die Einstellungen sind in verschiedene Bereiche unterteilt

## Arbeitszeiteinstellungen

### Standard-Arbeitszeitmodell
- Eine einheitliche Zeit für alle Arbeitstage
- Standardmäßig 8 Stunden pro Tag (Freitag 7 Stunden 50 Minuten)
- Stunden (0-23) und Minuten (0-59) einstellbar
- Pausenzeit (30 Minuten) wird automatisch bei über 6 Stunden abgezogen

### Individuelle Tageszeiten
- Separate Zeiten für jeden Arbeitstag möglich
- Per Schalter aktivierbar
- Einstellbar für:
  - Montag
  - Dienstag
  - Mittwoch
  - Donnerstag
  - Freitag
- Wochenenden werden nicht berücksichtigt

## Darstellung

### Theme
- Wahl zwischen Dark und Light Mode
- Sofortige Umschaltung
- Automatische Speicherung der Präferenz

### Farbschema
Anpassbare Farben für:
- Überstunden (Standard: Grün #83B818)
- Minusstunden (Standard: Rot)
- Ausgeglichene Zeit (Standard: Blau #03A9F4)
- Keine Einträge (Standard: Grau)
- Urlaub (Standard: Orange #FFB74D)

### Farbauswahl
- Vordefinierte Farben zur schnellen Auswahl
- HSV-Farbwähler für individuelle Farben
- Vorschau der gewählten Farbe
- "Farben zurücksetzen" Option verfügbar

## Datenbank-Einstellungen

### Speicherort
- Anzeige des aktuellen Datenbankpfads
- Möglichkeit zur Pfadänderung
- Neustart erforderlich nach Pfadänderung
- Warnung bei fehlenden Berechtigungen

### Datenexport
- Export als CSV-Datei
- Exportierte Daten:
  - Arbeitszeiteinträge
  - Urlaubseinträge

### Datenimport
- Import von CSV-Dateien
- Optionen:
  - Bestehende Daten überschreiben
  - Validierung der Import-Daten
- Warnung vor Datenverlust beim Überschreiben

## Datenspeicherung
- Lokale SQLite-Datenbank
- Keine Cloud-Anbindung notwendig
- Automatische Datenbankinitialisierung
- Benutzerauswahl des Speicherorts bei Erststart

## Tipps
- Regelmäßige Datenexporte als Backup empfohlen
- Farbschema an bevorzugtes Theme anpassen
- Arbeitszeitmodell vor Aktivierung prüfen
- Datenbankpfad merken für eventuelle Wiederherstellung

## Fehlerbehebung
Bei Problemen:
1. App neu starten
2. Berechtigungen für Datenbankpfad prüfen
3. Einstellungen exportieren und App neu installieren
4. Backup importieren

---

*Letzte Aktualisierung: Februar 2025*

Siehe auch: [Benutzerhandbuch](Benutzerhandbuch) | [Features](Features-im-Detail)