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
