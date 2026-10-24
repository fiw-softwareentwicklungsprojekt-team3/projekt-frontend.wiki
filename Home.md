# Studyplanner – Team 3

# Frontend-Dokumentation – HTW Studyplanner

Diese Wiki-Seite dokumentiert die Architektur, den technischen Aufbau, die lokalen Entwicklungswerkzeuge sowie die verbindlichen Design- und Layout-Regeln des Angular-Frontends.

---

## 1. Technologie-Stack & Voraussetzungen

Das Frontend basiert auf einer modernen Standalone-Architektur ohne klassische `NgModules`.

| Bereich | Technologie / Werkzeug | Version |
| :--- | :--- | :--- |
| **Framework** | Angular (Standalone Components, Signals) | `21.2.x` |
| **UI-Bibliothek** | Angular Material & CDK (Material 3) | `21.2.x` |
| **Sprache** | TypeScript | `~5.9.2` |
| **Styling** | SCSS (Global Styles + Component Styles) | – |
| **Laufzeitumgebung** | Node.js & npm | Node `v24.15.0`, npm `11.12.1` |
| **Test-Runner** | Vitest & JSDOM (`ng test`) | Vitest `4.x` |
| **CI/CD** | GitHub Actions (`frontend.yml`) | Ubuntu Latest / Node 24 |

---

## 2. Projekt- & Ordnerstruktur

Die Anwendung folgt einer klaren Trennung nach Verantwortlichkeiten (`core`, `shared`, `features`) unterhalb von `src/app/`:

```text
projekt-frontend/
├── .github/workflows/
│   └── frontend.yml                 # CI-Pipeline (Build & Unit-Tests)
├── public/                          # Statische Assets (Favicon etc.)
├── src/
│   ├── app/
│   │   ├── core/                    # Kernlogik, globale Services & Layout
│   │   │   ├── interceptors/        # HTTP-Interceptors (z. B. für Auth-Tokens)
│   │   │   ├── layout/
│   │   │   │   └── header/          # Globale Kopfzeile (HeaderComponent)
│   │   │   └── services/
│   │   │       ├── auth.service.ts  # Rollen- & Login-State (Angular Signals)
│   │   │       └── health.service.ts# Backend-Verbindungsprüfung (/api/health)
│   │   ├── shared/                  # Wiederverwendbare UI-Komponenten
│   │   │   └── components/
│   │   ├── features/                # Fachliche Seiten / Module
│   │   │   └── home/                # Startseite mit Registrierungs-Card (HomeComponent)
│   │   ├── app.ts                   # Root-Komponente (bindet Header & RouterOutlet ein)
│   │   ├── app.html                 # Grundgerüst (<app-header /> + <main><router-outlet /></main>)
│   │   ├── app.scss                 # Layout-Container (.main-content)
│   │   ├── app.routes.ts            # Zentrales Routing der Applikation
│   │   └── app.config.ts            # App-Provider (Router, HttpClient)
│   ├── index.html                   # HTML-Einstiegspunkt (lädt Roboto & Material Icons)
│   ├── main.ts                      # Bootstrapping der Angular-App
│   └── styles.scss                  # Globales Material-Theme & HTW-Farbvariablen
├── angular.json                     # Angular-CLI- & Build-Konfiguration
├── proxy.conf.json                  # Lokale Proxy-Weiterleitung an das Spring-Boot-Backend
└── package.json                     # Abhängigkeiten & npm-Skripte
```

### Bedeutung der Hauptordner:
* **`core/`**: Enthält alles, was anwendungsweit nur einmal existiert (Singleton-Services wie `AuthService` und `HealthService`, HTTP-Interceptors sowie das übergeordnete App-Layout wie den Header).
* **`shared/`**: Gedacht für kleinere, wiederverwendbare UI-Komponenten, Pipes oder Direktiven, die in mehreren Features genutzt werden.
* **`features/`**: Enthält die eigentlichen Seiten und Geschäftsprozesse der Anwendung (z. B. `home/`, später `modules/`, `plan/`, `dashboard/`).

---

## 3. Grundlayout & Rollenbasierte Navigation

### Seitenaufbau (`app.html`)
Jede Seite nutzt dasselbe Grundlayout:
1. **Kopfzeile (`<app-header />`):** Fixierte (`sticky`) Menüleiste am oberen Bildschirmrand.
2. **Inhaltsbereich (`<main class="main-content">`):** Zentrierter Bereich (`max-width: 1200px`), in den über `<router-outlet />` die jeweilige Unterseite geladen wird.

```text
┌────────────────────────────────────────────────────────────────────────┐
│  🎓 HTW Studyplanner     [Rollenabhängige Navigation]     [User / Login]│  <- HeaderComponent
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│                                                                        │
│                         <router-outlet />                              │  <- Hauptinhalt
│                   (z. B. Registrierungs-Card)                          │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### Rollen- & Navigationskonzept (`AuthService` & `HeaderComponent`)
Der `AuthService` verwaltet den aktuellen Anmeldestatus reaktiv über Angular **Signals** (`aktuelleRolle = signal<'STUDIERENDE' | 'PROFESSOR_IN' | null>(null)`). Abhängig von diesem Zustand passt sich die Oberfläche sofort an:

| Zustand / Rolle | Linke Navigation im Header | Rechter Bereich im Header | Startseite (`HomeComponent`) |
| :--- | :--- | :--- | :--- |
| **Nicht angemeldet (`null`)** | *(keine Menüpunkte)* | Button **`[login] Login`** (öffnet Dropdown mit Rollenwahl, Benutzername, Passwort, *Anmelden* & *Passwort vergessen?*) | Zeigt zentriert den Kasten **„Jetzt registrieren“** zur Kontoerstellung an |
| **Studierende:r (`STUDIERENDE`)** | **Module**, **Mein Studienplan** | Badge `🎓 Studierende:r` + Button **`[logout] Logout`** | Aktuell noch leerer Inhaltsbereich |
| **Lehrende:r (`PROFESSOR_IN`)** | **Dashboard**, **Modulangebote** | Badge `🧠 Lehrende:r` + Button **`[logout] Logout`** | Aktuell noch leerer Inhaltsbereich |

---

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

---

## 5. Lokale Entwicklung & Backend-Anbindung

### Installation & Start
```bash
cd projekt-frontend

# Abhängigkeiten sauber installieren
npm ci

# Entwicklungsserver starten (inkl. Proxy)
npm start
```
Die Anwendung ist anschließend unter **[http://localhost:4200](http://localhost:4200)** erreichbar.

### Proxy-Konfiguration (`proxy.conf.json`)
Damit es während der lokalen Entwicklung nicht zu CORS-Problemen kommt, leitet der Angular-Dev-Server alle Anfragen, die mit `/api` beginnen, automatisch an das lokal laufende Spring-Boot-Backend (`http://127.0.0.1:8080`) weiter:

```json
{
  "/api/**": {
    "target": "http://127.0.0.1:8080",
    "secure": false,
    "changeOrigin": true
  }
}
```

---

## 6. Qualitätssicherung & CI/CD

Bei jedem `git push` und jedem Pull Request wird automatisch die GitHub-Actions-Pipeline (`.github/workflows/frontend.yml`) ausgeführt. Sie stellt sicher, dass der Code jederzeit kompilierbar und getestet ist:

1. **Production Build prüfen:**
   ```bash
   npm run build
   ```
2. **Unit-Tests im Headless-Modus ausführen:**
   ```bash
   CI=true npm test -- --watch=false
   ```

---

## 7. Vorschau / Screenshot


#### 1. Startseite mit Registrierung und Login


<img width="1851" height="650" alt="image" src="https://github.com/user-attachments/assets/0343030a-acfc-4758-875c-4d8b7ad8d098" />


#### 2. Startseite nach Anmeldung mit Badge "Studierende:r", Navigation im Header und Logout


<img width="1851" height="650" alt="image" src="https://github.com/user-attachments/assets/30041fd7-4a93-4b33-ac89-5dffe7ce879b" />


#### 3. Startseite nach Anmeldung mit Badge "Lehrende:r", Navigation im Header und Logout


<img width="1850" height="650" alt="image" src="https://github.com/user-attachments/assets/4560ab73-574e-40c2-9712-6ee472ce00bd" />








