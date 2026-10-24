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