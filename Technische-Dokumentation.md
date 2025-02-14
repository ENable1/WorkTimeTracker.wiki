# Arbeitszeittracker - Technische Dokumentation

## Projektübersicht
Der Arbeitszeittracker ist eine Desktop-Anwendung, entwickelt mit Kotlin und Jetpack Compose für Desktop. Die Anwendung ermöglicht es Benutzern, ihre Arbeitszeiten zu erfassen, Urlaub zu verwalten und Statistiken über ihre Arbeitsmuster einzusehen.

## Hauptkomponenten

### Hauptanwendungsdateien

#### Main.kt
Der Einstiegspunkt der Anwendung. Diese Datei ist verantwortlich für:
- Initialisierung der Datenbank
- Einrichtung der UI mit Fensterkonfiguration
- Verwaltung des Anwendungszustands

Wichtige Funktionen:
```kotlin
fun main() {
    // Startet die Anwendung und initialisiert die Datenbank
}
```

#### App.kt
Die Haupt-UI-Komponente, die folgende Aspekte orchestriert:
- Gesamtlayout-Struktur
- Zustandsverwaltung der Anwendung
- Dialog-Management
- Integration aller Hauptkomponenten (Kalender, Formulare, Statistiken)

### Datenverwaltung

#### Database.kt
Zentrales Datenverwaltungssystem mit folgenden Funktionen:
- SQLite-Datenbankoperationen über Exposed ORM
- CRUD-Operationen für Arbeitszeiteinträge
- CRUD-Operationen für Urlaubseinträge
- Statistikberechnungen
- Import/Export-Funktionalität

Hauptfunktionen:
- `initialize()`: Richtet die Datenbankverbindung ein
- `getAllEntries()`: Holt alle Arbeitszeiteinträge
- `calculateAverageDuration()`: Berechnet durchschnittliche Arbeitszeiten
- `calculateTotalOvertime()`: Berechnet Gesamtüberstunden
- `addVacationWithOverwrite()`: Verwaltet Urlaubseinträge

#### WorkTimeEntry.kt
Datenklasse für Arbeitszeiteinträge mit Berechnungen für:
- Tägliche Arbeitsdauer
- Überstundenberechnung
- Pausenzeitanpassungen

### UI-Komponenten

#### Kalenderkomponenten

##### CalendarView.kt
Implementiert eine vollständige Kalenderansicht mit:
- Monatsnavigation
- Farbcodierte Tage basierend auf Arbeitsstatus
- Urlaubshervorhebung
- Interaktive Tagesauswahl

Hauptfunktionen:
```kotlin
@Composable
fun CalendarDialog(
    darkTheme: Boolean,
    entries: List<WorkTimeEntry>,
    vacations: List<VacationEntry>,
    onDayClick: (LocalDate, WorkTimeEntry?) -> Unit,
    onDismiss: () -> Unit
)
```

##### CalendarButton.kt
Eine Button-Komponente, die:
- Kalender-Dialog-Anzeige auslöst
- Kalenderzustand verwaltet
- Tagesauswahl-Events handhabt

#### Dialog-Komponenten

##### DatePickerDialog.kt
Individueller Datumswähler mit:
- Monats-/Jahresnavigation
- Visuelle Datumsauswahl
- Heute-Hervorhebung
- Bereichsauswahl-Unterstützung

##### TimePickerDialog.kt
Zeitauswahl-Dialog mit:
- Stunden-/Minutenauswahl
- Eingabevalidierung
- Zeitformatierung

##### VacationDialog.kt
Urlaubsverwaltungs-Dialog, der:
- Urlaubszeitraum-Auswahl handhabt
- Bestehende Urlaubseinträge anzeigt
- Konflikte mit Arbeitseinträgen verwaltet

### Utility-Komponenten

#### PreferencesUtils.kt
Verwaltet Anwendungseinstellungen einschließlich:
- Arbeitszeiteinstellungen
- Dark-Mode-Präferenz
- Zuletzt verwendete Zeiten
- Individuelle Tageseinstellungen

#### ColorSettings.kt
Handhabt Farbschema-Management:
- Überstunden-Anzeigefarben
- Urlaubsfarben
- Theme-Farben
- Farbpersistenz

#### FormatUtils.kt
Stellt Formatierungshilfsmittel bereit für:
- Zeitdauer-Anzeige
- Arbeitsstunden-Formatierung
- Einheitliche Zeitstring-Darstellung

### Theme und Styling

#### Theme.kt
Definiert das Anwendungsdesign mit:
- Hell-/Dunkel-Theme-Konfigurationen
- Benutzerdefinierte Farbpalette
- Material-Theme-Integration

## Hauptfunktionen

### Arbeitszeitverwaltung
- Tägliche Zeiterfassung
- Automatische Pausenzeitberechnung
- Überstunden-Tracking
- Flexible Arbeitszeitkonfiguration

### Urlaubsverwaltung
- Urlaubszeitraum-Erfassung
- Konflikterkennung mit Arbeitseinträgen
- Visuelle Kalenderintegration
- Urlaubseintrag-Verwaltung

### Statistiken
- Durchschnittliche Arbeitszeitberechnung
- Wochenstunden-Zusammenfassung
- Gesamtüberstunden-Tracking
- Tägliche Differenzberechnung

### Datenhandhabung
- CSV-Import/Export-Funktionalität
- Datenbank-Standort-Verwaltung
- Datenpersistenz
- Backup-Möglichkeiten

## Komponenten-Interaktionen

### Datenfluss
1. Benutzereingabe durch Formulare
2. Datenvalidierung in jeweiligen Komponenten
3. Datenbankoperationen durch Database.kt
4. UI-Updates durch Zustandsverwaltung
5. Statistik-Neuberechnung
6. Visuelle Rückmeldung durch Theme-Komponenten

### Zustandsverwaltung
- Zentralisierter Zustand in App.kt
- Komponenten-Level-Zustand für UI-Elemente
- Präferenzbasierte Zustandspersistenz
- Datenbankgestützte Datenzustände

### Event-Handling
1. Benutzerinteraktionen lösen Komponenten-Events aus
2. Events werden an übergeordnete Komponenten weitergeleitet
3. Zustandsaktualisierungen lösen UI-Aktualisierungen aus
4. Datenbankoperationen werden ausgeführt
5. Statistiken werden aktualisiert
6. UI reflektiert Änderungen

## Technische Aspekte

### Datenbankstruktur
- WorkTimes-Tabelle: Speichert Arbeitszeiteinträge
- Vacations-Tabelle: Verwaltet Urlaubszeiträume
- SQLite-Backend mit Exposed ORM

### Präferenzsystem
- Benutzerspezifische Einstellungsspeicherung
- Arbeitszeitkonfiguration
- Theme-Präferenzen
- Zuletzt verwendete Werte

### Zeitberechnungen
- Pausenzeithandhabung
- Überstundenberechnungen
- Wochen-/Monatszusammenfassungen
- Urlaubszeitraum-Management

## Best Practices

### Fehlerbehandlung
- Umfassende Fehlerdialoge
- Datenvalidierung
- Sichere Datenbankoperationen
- Eingabevalidierung

### UI/UX
- Konsistentes Theming
- Responsives Design
- Intuitive Navigation
- Visuelle Rückmeldung

### Datenverwaltung
- Sichere Datenbankoperationen
- Datenbackup-Unterstützung
- Import/Export-Möglichkeiten
- Präferenzpersistenz

# Dateiabhängigkeiten im Arbeitszeittracker

```mermaid
graph TD
    %% Hauptdateien
    Main[Main.kt]
    App[App.kt]
    DB[Database.kt]
    
    %% Utilities
    PrefUtils[PreferencesUtils.kt]
    ColorSettings[ColorSettings.kt]
    FormatUtils[FormatUtils.kt]
    DateTimeUtils[DateTimeUtils.kt]
    Theme[Theme.kt]
    
    %% Datenmodelle
    WorkTimeEntry[WorkTimeEntry.kt]
    VacationEntry[VacationEntry.kt]
    
    %% UI-Komponenten
    Calendar[CalendarView.kt]
    CalButton[CalendarButton.kt]
    EntryForm[EntryForm.kt]
    GroupedList[GroupedWorkTimeList.kt]
    Settings[SettingsView.kt]
    
    %% Dialoge
    DatePicker[DatePickerDialog.kt]
    TimePicker[TimePickerDialog.kt]
    VacDialog[VacationDialog.kt]
    EditDialog[EditWorkTimeDialog.kt]
    ErrorDialog[ErrorDialog.kt]
    ColorPicker[ColorPickerDialog.kt]
    
    %% UI-Common
    StatCard[StatisticsCard.kt]
    WorkTimeCard[WorkTimeCard.kt]
    WorkTimeInput[WorkTimeInput.kt]

    %% Hauptabhängigkeiten
    Main --> App
    Main --> DB
    App --> DB
    
    %% Utility-Abhängigkeiten
    App --> Theme
    App --> ColorSettings
    ColorSettings --> Theme
    
    %% Datenmodell-Abhängigkeiten
    DB --> WorkTimeEntry
    DB --> VacationEntry
    WorkTimeEntry --> PrefUtils
    
    %% UI-Komponenten-Abhängigkeiten
    App --> Calendar
    App --> EntryForm
    App --> GroupedList
    App --> Settings
    App --> StatCard
    
    %% Dialog-Abhängigkeiten
    App --> DatePicker
    App --> TimePicker
    App --> VacDialog
    App --> EditDialog
    App --> ErrorDialog
    
    %% Weitere Komponenten-Abhängigkeiten
    Calendar --> CalButton
    Calendar --> WorkTimeEntry
    Calendar --> VacationEntry
    Calendar --> ColorSettings
    
    GroupedList --> WorkTimeCard
    WorkTimeCard --> WorkTimeEntry
    WorkTimeCard --> FormatUtils
    
    EntryForm --> WorkTimeInput
    EntryForm --> PrefUtils
    EntryForm --> DatePicker
    
    Settings --> ColorPicker
    Settings --> ColorSettings
    Settings --> PrefUtils
    Settings --> DB
    
    StatCard --> FormatUtils
    
    EditDialog --> WorkTimeInput
    EditDialog --> WorkTimeEntry
    
    VacDialog --> DatePicker
    VacDialog --> DB
    VacDialog --> WorkTimeEntry
    VacDialog --> VacationEntry

    style Main fill:#f9f,stroke:#333,stroke-width:2px
    style App fill:#bbf,stroke:#333,stroke-width:2px
    style DB fill:#bfb,stroke:#333,stroke-width:2px
```

## Legende

### Hauptkomponenten
- 🟪 Main.kt: Einstiegspunkt der Anwendung
- 🟦 App.kt: Hauptanwendungskomponente
- 🟩 Database.kt: Zentrale Datenverwaltung

### Pfeile
Die Pfeile zeigen die Abhängigkeitsrichtung an:
- A --> B bedeutet: A verwendet/importiert B

### Gruppierungen
Die Komponenten sind nach ihrer Funktion gruppiert:
1. Hauptdateien
2. Utilities
3. Datenmodelle
4. UI-Komponenten
5. Dialoge
6. UI-Common-Komponenten