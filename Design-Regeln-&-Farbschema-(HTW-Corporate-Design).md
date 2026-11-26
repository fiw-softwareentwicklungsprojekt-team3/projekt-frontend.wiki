## 4. Design-Regeln & Farbschema (HTW Corporate Design)

Das visuelle Erscheinungsbild orientiert sich am Corporate Design der **HTW Berlin** und nutzt Angular Material (Material 3) mit der Schriftart `Roboto`.

### Semantische Statusfarben (`src/styles.scss`)
Für den Status von Modulen, Prüfungen und Hinweisen gelten im gesamten Projekt feste Farbbedeutungen, die als globale CSS-Variablen bereitstehen:

| Status / Bedeutung | Farbbezeichnung | Hex-Code | CSS-Variable | Verwendung im Studyplanner |
| :--- | :--- | :--- | :--- | :--- |
| **Bestanden / Primär** | HTW-Grün | `#76B900` | `--status-bestanden` / `--htw-green` | Header-Leiste, Primär-Buttons, erfolgreich abgeschlossene Module |
| **Belegt / Aktiv** | HTW-Blau | `#0082D1` | `--status-belegt` / `--htw-blue` | Im aktuellen Semester belegte / angemeldete Module |
| **Warnung / Hinweis** | HTW-Orange | `#FF5F00` | `--status-warnung` / `--htw-orange` | Ausstehende Voraussetzungen |
| **Gesperrt / Fehler** | Signalrot | `#d32f2f` | `--status-gesperrt` | Fehlermeldungen |
| **Offen / Geplant** | Neutralgrau | `#757575` | `--status-offen` | Noch nicht belegte Module im Studienverlaufsplan |

*Kontrast-Regel:* Auf dem hellen HTW-Grün (`#76B900`) wird für Texte und Icons im Header und auf Buttons ein abgedunkeltes Tannengrün (`#121e00`) verwendet, um ein optimales Kontrastverhältnis zu gewährleisten.

### Responsive Design & Breakpoints (`src/styles.scss`, `src/styles/_breakpoints.scss`, `src/app/core/layout/breakpoints.ts`)
Die Anwendung ist für mobile Endgeräte (Referenzbreite `375 px` / iPhone SE), Tablets und Desktop-Bildschirme ausgelegt. Alle Breakpoints sind zentral definiert und angelehnt an Angular Material / CDK:

| Bereich | Breite | Media-Query | SCSS-Mixin / TS-Konstante | Verwendung im Studyplanner |
| :--- | :--- | :--- | :--- | :--- |
| **Mobil (schmal)** | `< 600 px` | `(max-width: 599.98px)` | `@include bp.mobile` / `APP_BREAKPOINTS.mobile` | Kompaktes Padding (`.main-content`), gestapelte Filter, Modulkatalog (`/modules`) als Kartenansicht, angepasste Abstände auf `/`, `/login` und `/profile` |
| **Tablet (mittel)** | `600 px – 959,98 px` | `(min-width: 600px) and (max-width: 959.98px)` | `@include bp.tablet` / `APP_BREAKPOINTS.tablet` | Tabellenansicht im Modulkatalog; Header nutzt weiterhin das kompakte Menü |
| **Kompakte Navigation** | `< 960 px` | `(max-width: 959.98px)` | `APP_BREAKPOINTS.compactNav` | Header-Navigation als `mat-icon-button` mit `mat-menu` (alle Menüpunkte inkl. Profil & Logout erreichbar); Sitzungshinweis als Banner unterhalb der Toolbar |
| **Kompakter Desktop** | `960 px – 1279,98 px` | `(min-width: 960px)` / `(max-width: 1279.98px)` | `@include bp.desktop` / `@include bp.below-desktop` | Reguläre einzeilige Header-Navigation; E-Mail-Adresse und Backend-Status-Text ausgeblendet |
| **Breiter Desktop** | `>= 1280 px` | `(min-width: 1280px)` | `APP_BREAKPOINTS.desktopWide` | Vollständiger Header inkl. Backend-Status-Text und E-Mail-Adresse (`text-overflow: ellipsis`) |

*Hinweis zu den CSS-Variablen in `src/styles.scss`:* Die dort hinterlegten Variablen `--bp-mobile` (`600px`), `--bp-tablet` (`960px`) und `--bp-desktop` (`1280px`) dienen als zentrale Referenzwerte zur Dokumentation, da CSS-Custom-Properties in `@media`-Queries nicht direkt mit `var()` verwendet werden können. Im Code werden ausschließlich die Mixins aus `src/styles/_breakpoints.scss` (Styling) bzw. `APP_BREAKPOINTS` aus `src/app/core/layout/breakpoints.ts` (`BreakpointObserver`) genutzt.

#### Verbindliche Regeln für bestehende und neue Seiten
- **Kein horizontales Scrollen bei `375 px`:** Alle Seiten müssen auf iPhone-SE-Breite (`375 px`) ohne seitliches Scrollen bedienbar sein (`box-sizing: border-box`, flexible Flex-/Grid-Layouts, `min-width: 0` und `overflow-wrap: anywhere` bei langen Begriffen oder E-Mail-Adressen).
- **Overlays auf schmalen Bildschirmen:** `mat-menu`-Panels sind in `src/styles.scss` auf `max-width: calc(100vw - 16px)` begrenzt, damit Dropdowns nicht über den Viewport hinausragen.
- **Zentrale Breakpoints statt Hardcoding:** Keine eigenen Pixel-Werte in Komponenten-Styles erfinden, sondern die zentralen Mixins bzw. `APP_BREAKPOINTS` verwenden.
- **Style-Budget einhalten:** Komponenten-Styles müssen beim Production-Build (`npm run build`) unter dem `anyComponentStyle`-Budget von `4 kB` bleiben.