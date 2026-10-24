## 4. Design-Regeln & Farbschema (HTW Corporate Design)

Das visuelle Erscheinungsbild orientiert sich am Corporate Design der **HTW Berlin** und nutzt Angular Material (Material 3) mit der Schriftart `Roboto`.

### Semantische Statusfarben (`src/styles.scss`)
Für den Status von Modulen, Prüfungen und Hinweisen gelten im gesamten Projekt feste Farbbedeutungen, die als globale CSS-Variablen bereitstehen:

| Status / Bedeutung | Farbbezeichnung | Hex-Code | CSS-Variable | Verwendung im Studyplanner |
| :--- | :--- | :--- | :--- | :--- |
| **Bestanden / Primär** | HTW-Grün | `#76B900` | `--status-bestanden` / `--htw-green` | Header-Leiste, Primär-Buttons, erfolgreich abgeschlossene Module |
| **Belegt / Aktiv** | HTW-Blau | `#0082D1` | `--status-belegt` / `--htw-blue` | Im aktuellen Semester belegte / angemeldete Module |
| **Warnung / Hinweis** | HTW-Orange | `#FF5F00` | `--status-warnung` / `--htw-orange` | Ausstehende Voraussetzungen |
| **Gesperrt / Fehler** | Signalrot | `#d32f2f` | `--status-gesperrt` |Fehlermeldungen |
| **Offen / Geplant** | Neutralgrau | `#757575` | `--status-offen` | Noch nicht belegte Module im Studienverlaufsplan |

*Kontrast-Regel:* Auf dem hellen HTW-Grün (`#76B900`) wird für Texte und Icons im Header und auf Buttons ein abgedunkeltes Tannengrün (`#121e00`) verwendet, um ein optimales Kontrastverhältnis zu gewährleisten.
