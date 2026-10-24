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
