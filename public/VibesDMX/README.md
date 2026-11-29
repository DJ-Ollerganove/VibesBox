# VibesDMX – Spurensicherung

Dieses Verzeichnis sichert **Hinweise** zur VibesDMX-Wiederherstellung. Es enthält **keine** Fixture-Datenbank.

## Korrektur (Swen, 29. Nov 2026)

Die gesuchte Library ist **Swens eigene** Download-DB (Lampen/Fixtures einzeln downloadbar) – **keine** Avolites-/myDMX-Fremdlibrary.

## Status der Suche

- GitHub [DJ-Ollerganove/VibesDMX](https://github.com/DJ-Ollerganove/VibesDMX): nur Initial-Commit (`.gitignore`) – kein App-Code, keine Fixture-Files.
- In VibesBox / Hosting / belegtem Firebase-Projekt `dj-ollerganove`: **keine** eigene Fixture-Download-DB gefunden.
- `storage.rules` kennt nur Logos/Profile – keine Fixture-Pfade.
- **Blocker:** Firebase CLI hier nicht eingeloggt → weitere Firebase-Projekte nicht listbar.

Details (Agent Store): `docs/vibesdmx-own-fixture-db.md`.

## Dateien hier

| Datei | Zweck |
|-------|--------|
| `.gitignore` | Spiegel vom leeren VibesDMX-GitHub-Repo |
| `fixture-library-sources.json` | Suchstatus + Blocker (keine DB-Daten) |
| `README.md` | Kurzüberblick |

**Nicht** committen: Fixture-Binaries, Massendumps, Secrets.
