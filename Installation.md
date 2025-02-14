# Installation

## Systemvoraussetzungen

- **Betriebssystem:** Windows 10 oder Windows 11
- **Java Runtime Environment (JRE):** Version 11 oder höher
- **Arbeitsspeicher:** Mindestens 4 GB RAM empfohlen 
- **Festplattenspeicher:** Mindestens 400 MB freier Speicherplatz

## Source Code & Entwicklung

Der Source Code der Anwendung kann auf allen Betriebssystemen (Windows, macOS, Linux) heruntergeladen und kompiliert werden. Hierzu wird benötigt:

- Git für das Klonen des Repositories
- Java Development Kit (JDK) 11 oder höher
- Ein Java-IDE wie IntelliJ IDEA oder Eclipse
- Gradle als Build-Tool (wird automatisch durch das Projekt konfiguriert)

## Installation der Anwendung

**Hinweis:** Die veröffentliche Anwendung von uns ist nur unter Windows lauffähig, da sie als Windows-spezifische .exe-Datei bereitgestellt wird.

### Installations-Schritte

1. Laden Sie die neueste Version der .exe-Datei von der [Release-Seite](https://github.com/ENable1/WorkTimeTracker/releases) herunter
2. Führen Sie die heruntergeladene .exe-Datei aus
3. Wählen Sie bei erstem Start einen Speicherort für die Datenbank aus
4. Die App ist sofort einsatzbereit

### Ersteinrichtung

Nach dem ersten Start der Anwendung:

1. Wählen Sie den gewünschten Speicherort für die Datenbank
  - Klicken Sie auf "Durchsuchen"
  - Wählen Sie einen geeigneten Ordner
  - Die Datenbank wird automatisch erstellt

2. Konfigurieren Sie die Grundeinstellungen:
  - Arbeitszeitmodell festlegen
  - Dark/Light Mode auswählen (optional)
  - Farbschema anpassen (optional)

## Fehlerbehebung

### Häufige Probleme

**Problem:** App startet nicht
- Prüfen Sie, ob Java 11 oder höher installiert ist
- Führen Sie die .exe mit Administratorrechten aus

**Problem:** Keine Schreibrechte für Datenbank
- Wählen Sie einen Ordner mit Schreibberechtigung
- Führen Sie die App als Administrator aus

**Problem:** Java nicht gefunden
1. Laden Sie das JRE von der [offiziellen Java-Website](https://www.java.com) herunter
2. Installieren Sie Java
3. Starten Sie die App neu

## Support

Bei weiteren Problemen oder Fragen:
1. Prüfen Sie die [FAQ](https://github.com/ENable1/WorkTimeTracker/discussions)
2. Erstellen Sie ein Issue im GitHub Repository
3. Überprüfen Sie die [Systemanforderungen](#systemvoraussetzungen)