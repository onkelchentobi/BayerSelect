# BayerSelect

**A lightweight photo culling tool for photographers.**

BayerSelect helps photographers review, compare, rate and sort large collections of photos before editing them in a RAW development application.

It is designed for selecting the best images — not for developing RAW files.

> **Status: Beta**
>
> BayerSelect is currently under development. Some features and file-format support may depend on the camera model and browser. Always keep a backup of your original photos.

## Features

- **Photo overview:** Browse images in a folder and its subfolders.
- **RAW previews:** Extracts embedded JPEG previews from supported RAW files. RAW files themselves are not developed or modified.
- **RAW + JPEG grouping:** Optionally displays matching RAW and JPEG files together.
- **Ratings:** Assign one to five stars to your photos.
- **Selection labels:** Mark images as Keep, Maybe or Reject.
- **Colour labels:** Add colour markers to organize your selection.
- **Filtering and sorting:** Sort by filename, capture date, focal length, aperture, shutter speed or rating. Filter by rating and selection status.
- **Image comparison:** View multiple images side by side to make selection easier.
- **Zoom and navigation:** Inspect details and navigate through your images using the keyboard.
- **Image analysis:** Includes a histogram, highlight/shadow clipping view and a sharpness measurement tool.
- **Duplicate detection:** Find identical files and visually similar images.
- **File management:** Move rejected files into a separate folder and restore them later.
- **Responsive interface:** Designed for desktop and mobile screens.
- **English and German interface:** Switch languages directly in the application.

## How it works

BayerSelect reads image files from a selected folder and displays their previews.

For RAW files, the application attempts to extract an embedded JPEG preview. This makes it possible to review RAW images without rendering the full RAW data.

**Important:** BayerSelect is a culling and selection tool. It does not replace a RAW converter or image editor. The original RAW files remain the source files for subsequent editing in applications such as BayerLab or other RAW development software.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a supported browser.
3. Select the folder containing your photos.
4. Review, compare and rate your images.
5. Filter your selection and decide which photos you want to keep.

No installation or server is required for basic use.

## Browser compatibility

BayerSelect uses modern browser features.

For the best desktop experience, use a recent version of **Google Chrome or Microsoft Edge**.

Folder access and moving files require browser support for the File System Access API and the necessary permissions.

On mobile devices, you can select and review photos, but direct folder-based file management may not be available.

## Supported file types

The application recognizes common image formats and a range of RAW extensions, including:

- JPEG / JPG
- PNG
- WebP
- CR2 / CR3
- NEF
- ARW
- DNG
- RAF
- RW2
- ORF
- PEF
- SRW
- and other RAW extensions recognized by the application

Preview extraction and metadata availability can vary between camera manufacturers and models. Not every RAW file is guaranteed to provide a readable preview.

## Keyboard shortcuts

| Key | Action |
|---|---|
| Arrow keys | Navigate between images |
| Space / Enter | Open or close image view |
| V | Compare images |
| M | Mark or unmark an image for comparison |
| 1–5 | Set star rating |
| 0 | Remove star rating |
| Y | Mark as Keep |
| C | Mark as Maybe |
| X / Delete | Mark as Reject |
| U | Remove selection status |
| Q | Clear ratings, colour labels and selection status |
| Shift + 1–5 | Set colour label |
| R | Rotate image clockwise |
| Shift + R | Rotate image counter-clockwise |
| Z | Cycle through zoom levels |
| Shift + Z | Cycle zoom levels backwards |
| + / - | Zoom in / out |
| Tab | Switch between comparison panes |
| Page Up / Page Down | Navigate comparison pairs |
| K | Toggle clipping display |
| I | Toggle image information and histogram |
| / | Search image metadata |
| S | Measure sharpness |
| F | Toggle fullscreen |
| Esc | Close current view |
| Ctrl / Shift + Click | Add or remove images from comparison selection |

## File handling and data storage

Ratings, labels and selection information are stored locally in the browser using local storage.

This means that your selections are not automatically synchronized between different browsers or devices.

When using the folder-based workflow in a supported desktop browser, rejected files can be moved into a folder named:

`_BayerSelect_Papierkorb`

The application is designed to move files rather than delete them. A restore function is provided to move files back to their original locations.

**Important:** Keep backups of your photographs. Browser permissions, storage availability and file-system errors can affect file operations. Test file moving and restoring with copies before using the feature on important photo collections.

## Privacy

BayerSelect is designed to run locally in your browser.

Your photo collection is processed locally by the application. No account or cloud upload is required for its basic functionality.

Ratings and selection data are stored in the browser's local storage.

## Development status

BayerSelect is an evolving project. The current version is a standalone HTML application.

Possible future improvements include:

- More extensive RAW preview compatibility
- Improved performance for very large photo collections
- More robust storage and recovery mechanisms
- Further duplicate-detection improvements
- A dedicated desktop application

## License

No open-source license is currently specified. Unless a license is added to this repository, all rights remain with the copyright holder.

## Feedback

Feedback, bug reports and suggestions are welcome. Please include your browser, operating system and, where relevant, your camera model and RAW file format.

---

# BayerSelect

**Ein schlankes Werkzeug zur Foto-Vorauswahl für Fotografen.**

BayerSelect unterstützt Fotografen dabei, große Fotosammlungen durchzusehen, Bilder zu vergleichen, zu bewerten und zu sortieren, bevor sie in einer RAW-Entwicklungssoftware bearbeitet werden.

Der Schwerpunkt liegt auf der Auswahl der besten Bilder – nicht auf der Entwicklung von RAW-Dateien.

> **Status: Beta**
>
> BayerSelect befindet sich noch in der Entwicklung. Einige Funktionen und die Unterstützung bestimmter Dateiformate können vom Kameramodell und vom verwendeten Browser abhängen. Bewahre immer eine Sicherungskopie deiner Originalbilder auf.

## Funktionen

- **Fotoübersicht:** Bilder in einem ausgewählten Ordner und dessen Unterordnern anzeigen.
- **RAW-Vorschauen:** Extrahiert eingebettete JPEG-Vorschaubilder aus unterstützten RAW-Dateien. Die RAW-Dateien selbst werden nicht entwickelt oder verändert.
- **RAW + JPEG gruppieren:** Zusammengehörige RAW- und JPEG-Dateien können gemeinsam angezeigt werden.
- **Bewertungen:** Bilder mit einem bis fünf Sternen bewerten.
- **Auswahlmarkierungen:** Bilder als Behalten, Vielleicht oder Ausschuss markieren.
- **Farbmarkierungen:** Farbige Kennzeichnungen zur Organisation der Auswahl verwenden.
- **Filtern und Sortieren:** Nach Dateiname, Aufnahmedatum, Brennweite, Blende, Verschlusszeit oder Bewertung sortieren. Nach Bewertung und Auswahlstatus filtern.
- **Bildvergleich:** Mehrere Bilder nebeneinander betrachten, um die Auswahl zu erleichtern.
- **Zoom und Navigation:** Details prüfen und Bilder bequem per Tastatur durchsehen.
- **Bildanalyse:** Histogramm, Anzeige von Lichter- und Schatten-Clipping sowie eine Schärfemessung.
- **Duplikaterkennung:** Identische Dateien und visuell ähnliche Bilder finden.
- **Dateiverwaltung:** Als Ausschuss markierte Dateien in einen separaten Ordner verschieben und später wiederherstellen.
- **Responsive Oberfläche:** Für Desktop- und Mobilbildschirme ausgelegt.
- **Deutsche und englische Oberfläche:** Sprache direkt in der Anwendung umschalten.

## Funktionsweise

BayerSelect liest Bilddateien aus einem ausgewählten Ordner ein und zeigt deren Vorschauen an.

Bei RAW-Dateien versucht die Anwendung, ein eingebettetes JPEG-Vorschaubild zu extrahieren. Dadurch lassen sich RAW-Aufnahmen sichten, ohne die vollständigen RAW-Daten entwickeln zu müssen.

**Wichtig:** BayerSelect ist ein Werkzeug zur Bildsichtung und Vorauswahl. Es ersetzt keinen RAW-Konverter und keine Bildbearbeitung. Die originalen RAW-Dateien bleiben die Grundlage für die anschließende Bearbeitung in BayerLab oder einer anderen RAW-Entwicklungssoftware.

## Erste Schritte

1. Dieses Repository herunterladen oder klonen.
2. Die Datei `index.html` in einem unterstützten Browser öffnen.
3. Den Ordner mit den Fotos auswählen.
4. Bilder sichten, vergleichen und bewerten.
5. Die Auswahl filtern und entscheiden, welche Bilder behalten werden sollen.

Für die grundlegende Nutzung ist weder eine Installation noch ein Server erforderlich.

## Browser-Kompatibilität

BayerSelect verwendet moderne Browserfunktionen.

Für die beste Desktop-Erfahrung empfiehlt sich eine aktuelle Version von **Google Chrome oder Microsoft Edge**.

Der direkte Zugriff auf Ordner und das Verschieben von Dateien setzen voraus, dass der Browser die File System Access API unterstützt und die erforderlichen Berechtigungen erteilt wurden.

Auf Mobilgeräten können Fotos ausgewählt und gesichtet werden. Die direkte Dateiverwaltung über Ordner ist dort möglicherweise nicht verfügbar.

## Unterstützte Dateiformate

Die Anwendung erkennt gängige Bildformate und verschiedene RAW-Dateiendungen, darunter:

- JPEG / JPG
- PNG
- WebP
- CR2 / CR3
- NEF
- ARW
- DNG
- RAF
- RW2
- ORF
- PEF
- SRW
- sowie weitere von der Anwendung erkannte RAW-Endungen

Die Extraktion von Vorschaubildern und das Auslesen von Metadaten können je nach Kamerahersteller und Modell unterschiedlich funktionieren. Nicht jede RAW-Datei liefert garantiert eine lesbare Vorschau.

## Tastenkürzel

| Taste | Funktion |
|---|---|
| Pfeiltasten | Zwischen Bildern navigieren |
| Leertaste / Enter | Bildansicht öffnen oder schließen |
| V | Bilder vergleichen |
| M | Bild für den Vergleich markieren oder Markierung aufheben |
| 1–5 | Sternebewertung vergeben |
| 0 | Sternebewertung entfernen |
| Y | Als Behalten markieren |
| C | Als Vielleicht markieren |
| X / Entf | Als Ausschuss markieren |
| U | Auswahlstatus zurücksetzen |
| Q | Bewertungen, Farbmarkierungen und Auswahlstatus löschen |
| Shift + 1–5 | Farbmarkierung setzen |
| R | Bild im Uhrzeigersinn drehen |
| Shift + R | Bild gegen den Uhrzeigersinn drehen |
| Z | Zoomstufen durchschalten |
| Shift + Z | Zoomstufen rückwärts durchschalten |
| + / - | Vergrößern / Verkleinern |
| Tab | Zwischen Vergleichsansichten wechseln |
| Bild auf / Bild ab | Vergleichspaare wechseln |
| K | Clipping-Anzeige umschalten |
| I | Bildinformationen und Histogramm anzeigen |
| / | Bildmetadaten durchsuchen |
| S | Schärfe messen |
| F | Vollbildmodus umschalten |
| Esc | Aktuelle Ansicht schließen |
| Strg / Shift + Klick | Bilder zur Vergleichsauswahl hinzufügen oder daraus entfernen |

## Dateiverwaltung und Datenspeicherung

Bewertungen, Farbmarkierungen und Auswahlstatus werden lokal im Browser über den Local Storage gespeichert.

Die Auswahl wird dadurch nicht automatisch zwischen verschiedenen Browsern oder Geräten synchronisiert.

Bei Verwendung des ordnerbasierten Arbeitsablaufs in einem unterstützten Desktop-Browser können als Ausschuss markierte Dateien in einen Ordner mit folgendem Namen verschoben werden:

`_BayerSelect_Papierkorb`

Die Anwendung ist darauf ausgelegt, Dateien zu verschieben und nicht zu löschen. Über eine Wiederherstellungsfunktion können Dateien an ihre ursprünglichen Speicherorte zurückgeschoben werden.

**Wichtig:** Erstelle Sicherungskopien deiner Fotos. Browserberechtigungen, verfügbarer Speicherplatz und Dateisystemfehler können Dateioperationen beeinflussen. Teste das Verschieben und Wiederherstellen zunächst mit Kopien, bevor du die Funktion auf wichtige Fotosammlungen anwendest.

## Datenschutz

BayerSelect ist dafür ausgelegt, lokal im Browser zu laufen.

Deine Fotosammlung wird lokal durch die Anwendung verarbeitet. Für die grundlegende Nutzung sind weder ein Benutzerkonto noch ein Upload in eine Cloud erforderlich.

Bewertungen und Auswahlmarkierungen werden im lokalen Browserspeicher abgelegt.

## Entwicklungsstand

BayerSelect ist ein Projekt in laufender Entwicklung. Die aktuelle Version ist eine eigenständige HTML-Anwendung.

Mögliche zukünftige Verbesserungen:

- Erweiterte Kompatibilität bei RAW-Vorschaubildern
- Verbesserte Performance bei sehr großen Fotosammlungen
- Zuverlässigere Speicher- und Wiederherstellungsmechanismen
- Weitere Verbesserungen der Duplikaterkennung
- Eine eigenständige Desktop-Anwendung

## Lizenz

Aktuell ist noch keine Open-Source-Lizenz festgelegt. Solange diesem Repository keine Lizenz hinzugefügt wird, verbleiben sämtliche Rechte beim Urheber.

## Feedback

Feedback, Fehlerberichte und Verbesserungsvorschläge sind willkommen. Bitte gib dabei möglichst auch deinen Browser, dein Betriebssystem und – falls relevant – dein Kameramodell sowie das verwendete RAW-Dateiformat an.
