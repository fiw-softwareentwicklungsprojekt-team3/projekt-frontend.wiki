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
