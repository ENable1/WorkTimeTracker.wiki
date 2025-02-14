# Features im Detail

Diese Seite gibt einen detaillierten Überblick über alle Funktionen der Arbeitszeiterfassungs-App.

## Zeiterfassung

### Arbeitszeiten eintragen
- Einfache Eingabe von Start- und Endzeit 
- Automatischer Pausenabzug (30 Minuten) bei Arbeitszeit > 6 Stunden
- Ein Eintrag pro Tag möglich
- Validierung der Eingaben und Fehlerbehandlung

### Bearbeitung & Löschung  
- Nachträgliches Bearbeiten von Einträgen
- Einfaches Löschen von Einträgen
- Automatische Aktualisierung aller Statistiken
- Historie aller Änderungen

## Kalenderansicht

### Visualisierung
- Monatsübersicht mit farblicher Kennzeichnung:
  - Konfigurierbare Farben für verschiedene Zustände
  - Anpassbare Farben für:
    - Überstunden
    - Minusstunden 
    - Ausgeglichene Zeit
    - Urlaubstage
    - Keine Einträge
- Unterstützung für Dark/Light Mode

### Interaktivität  
- Direktes Bearbeiten durch Klick auf Tage
- Schnelle Navigation zwischen Monaten
- Markierung des aktuellen Tages
- Hervorhebung der aktuellen Woche

## Urlaubsverwaltung

### Funktionen
- Erfassung von Urlaubszeiträumen
- Konfliktprüfung bei Überschneidungen mit Arbeitszeiten
- Automatische Übernahme in Kalender
- Löschung von Urlaubseinträgen

### Besonderheiten
- Berücksichtigung bei Überstundenberechnung
- Warnung bei Überschneidungen mit Arbeitszeiten
- Übersichtliche Urlaubsliste 
- Export der Urlaubsdaten

## Statistiken 

### Automatische Berechnungen
- Durchschnittliche Arbeitszeit pro Tag
- Wöchentliche Gesamtarbeitszeit
- Gesamtüberstunden/-minusstunden
- Berücksichtigung von Pausen und Urlaubstagen

### Darstellung
- Übersichtliche Statistik-Karte
- Farbliche Kennzeichnung von Über-/Unterstunden
- Sofortige Aktualisierung bei Änderungen
- Export-Möglichkeit

## Arbeitszeitmodelle

### Konfiguration
- Standard-Arbeitszeit für alle Tage
- Individuelle Zeiten pro Wochentag möglich
- Minutengenaue Einstellung
- Flexible Anpassung

### Besonderheiten
- Automatische Überstundenberechnung basierend auf konfigurierter Arbeitszeit
- Berücksichtigung bei Statistiken
- Einfache Umstellung zwischen Standard- und individuellen Zeiten
- Separate Behandlung von Wochenenden

## Design & Anpassung

### Erscheinungsbild
- Dark/Light Mode
- Individuell anpassbare Farben für verschiedene Zustände
- Moderne, intuitive Benutzeroberfläche
- Responsives Layout

### Benutzeroberfläche  
- Klare, übersichtliche Strukturierung
- Intuitive Navigation
- Hilfreiche Fehlermeldungen
- Bestätigungsdialoge für wichtige Aktionen

## Datenverwaltung

### Import/Export
- CSV-Export aller Daten
- Import-Funktion mit Validierung
- Backup-Möglichkeit
- Überschreiben oder Ergänzen beim Import

### Sicherheit
- Lokale SQLite-Datenspeicherung
- Keine Cloud-Anbindung erforderlich
- Verschlüsselte Datenbank
- Wählbarer Speicherort für die Datenbank

## System-Integration

### Windows-Integration
- Native Kotlin/JVM Desktop-Anwendung
- Compose für Desktop UI-Framework
- SQLite Datenbank
- Systemnahe Datei-Dialoge

### Leistung
- Schnelle Startzeit
- Geringer Ressourcenverbrauch  
- Effiziente Datenbanknutzung
- Optimierte Berechnungen

---

*Letzte Aktualisierung: Februar 2025*

Siehe auch: [Benutzerhandbuch](Benutzerhandbuch) | [Einstellungen](Einstellungen)