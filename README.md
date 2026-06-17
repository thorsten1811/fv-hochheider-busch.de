# Förderverein Website

SvelteKit-Website im Static-Site-Mode mit Firebase Hosting und Google Workspace (Apps Script) als Formular-Backend.

## Lokale Entwicklung

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
```

Der Build wird nach `build/` geschrieben und ist für Firebase Hosting vorbereitet.

## Setup-Plan (End-to-End)

1. Firebase Projekt anlegen
2. Projekt-ID in `.firebaserc` setzen
3. Service-Account-JSON erstellen (Firebase/GCP)
4. GitHub Secrets setzen:
   - `FIREBASE_SERVICE_ACCOUNT` (kompletter JSON-Inhalt)
   - `FIREBASE_PROJECT_ID` (z. B. `foerderverein-prod`)
5. Deploy-Pipeline aktivieren (`.github/workflows/deploy.yml`)
6. Google Sheet für Anträge anlegen
7. Google Apps Script als Web-App deployen
8. Formular im Frontend gegen Apps-Script-URL verbinden
9. End-to-End testen (Formular -> Sheet + Mail)

## Google Apps Script (Nächste Schritte)

- `doPost(e)` implementieren (JSON einlesen, validieren, `appendRow`, `MailApp.sendEmail`)
- Web-App deployen mit:
  - Zugriff: „Jeder“
  - Ausführung als: „Ich“
- Web-App URL als Umgebungsvariable im Frontend nutzen (z. B. `PUBLIC_REGISTRATION_API_URL`)

## CI/CD

Bei Push auf `main`:
- `npm ci`
- `npm run build`
- Deploy nach Firebase Hosting (`live` Channel)
