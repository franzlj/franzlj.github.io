# Mini-Apps von GitHub Pages entfernen

## Ziel und Scope

Auf `feature/apps-von-github-pages-entfernen` alle fünf Mini-Apps (`split-bill`, `tageslicht-atlas`, `e-auto-kostenvergleich`, `live-activities-studio`, `ev-reichweite`) einschließlich des gesamten `apps/`-Ordners und der Übersichtsseite `apps/index.html` aus dem Repository entfernen. Die Profilseite `index.html` bleibt vollständig erhalten.

Nicht Bestandteil: neue Funktionen, Weiterleitungen, Backend, Abhängigkeiten oder Änderungen an `assets/`, `vendor/` und `.nojekyll`.

## Festgelegte Entscheidungen

- `apps/` vollständig löschen; die Übersicht und ihr Filter-Skript `apps/apps.js` gehen mit.
- Den Link `apps/` in der Profil-Navigation entfernen, alle übrigen Profilinhalte und das Baum-Modul unverändert lassen.
- Nur noch von den Apps verwendete CSS-Tokens und Overview-Styles entfernen; Profil-Styles und Skill-Tokens bleiben.
- Alte App-URLs nach dem Deployment auf 404 stellen; keine Redirects ohne gesonderte Anweisung.
- Umsetzung per Feature-Branch und PR gegen `main`, Merge-Commit; keine direkten Änderungen oder Pushes auf `main`.

## Dateien und geordnete Änderungen

1. **Commit: Mini-Apps und Navigation entfernen**
   - Löschen: `apps/index.html`, `apps/apps.js` sowie
     - `apps/split-bill/{index.html,app.css,app.js}`
     - `apps/tageslicht-atlas/{index.html,app.css,app.js}`
     - `apps/e-auto-kostenvergleich/{index.html,app.css,app.js}`
     - `apps/ev-reichweite/{index.html,app.css,app.js}`
     - `apps/live-activities-studio/{index.html,app.css,app.js,mdi.js}`
   - In `index.html` nur das Element `<a href="apps/">Mini-Apps</a>` aus `.site-nav` entfernen.

2. **Commit: App-spezifische Reste und Dokumentation bereinigen**
   - In `style.css` die Tokens `--app-smarthome`, `--app-emobil` und `--app-alltag` in `:root` und im Dark-Mode-Block sowie den Block ab `/* Mini-Apps-Übersicht: Kacheln */` bis Dateiende entfernen. Das betrifft `.visually-hidden`, `.app-search`, `.app-empty`, `.app-section`, `.app-grid` und `.app-tile*`; zuvor keine weitere Verwendung in den verbleibenden Seiten prüfen.
   - In `README.md` den Eintrag `/apps/` entfernen und den Profil-Eintrag `/` behalten.
   - In `CLAUDE.md` die `apps/`-Struktureinträge, die Anleitung „Mini-App hinzufügen“, die Mini-App-spezifische Branch-Regel und das `apps/`-Beispiel in „Neue Hauptsektion“ entfernen oder auf die Profil-only-Struktur umschreiben. Die allgemeinen Feature-Branch-, PR- und Merge-Commit-Regeln bleiben unverändert.

## Tests und Verifizierung

Es gibt keine automatisierte Testsuite und keinen Build-Schritt. Nach der Umsetzung:

- `git diff --check`
- `test ! -e apps && test -f index.html`
- `git grep -n -E 'apps/|apps\.js|Mini-Apps|app-(grid|tile|search|section|empty|alltag|emobil|smarthome)' -- index.html style.css README.md CLAUDE.md` erwartet keine Treffer.
- Lokalen statischen Smoke-Test im Browser: `/` zeigt Profil, Navigation und Baum; kein Mini-Apps-Link, kein horizontales Scrollen auf Mobilgeräten. `/apps/` und die fünf alten App-Pfade liefern 404.
- Nach Merge und GitHub-Pages-Deployment die Profilseite unter `https://franzlj.github.io/` und die alten App-URLs erneut prüfen. PR-Beschreibung mit diesen Ergebnissen und Merge-Commit verwenden.

## Sicherheit, Datenschutz und Abhängigkeiten

- Statische, öffentliche Seite ohne Secrets, API-Keys, Backend oder neue Datenverarbeitung; keine Datenmigration im Repository.
- Browser-seitige Daten der gelöschten Apps werden durch diese Änderung nicht migriert oder gelöscht.
- Keine neuen Pakete, Build-Tools oder Setup-Schritte; bestehende statische HTML/CSS/JS-Struktur und GitHub Pages bleiben die einzige Auslieferung.

## Setup-Grenzen, Risiken und Restrisiken

- Diese Planungsphase ändert nur diese Plan-Datei; kein Push und kein PR. Ein späterer Push benötigt eine frische Bestätigung.
- Risiko: versehentliches Entfernen gemeinsamer Profil-Styles. Durch die gezielten Blöcke und den Browser-Smoke-Test begrenzt.
- Restrisiko: externe Bookmarks oder Links auf alte App-URLs funktionieren nach dem Entfernen nicht mehr; zwischenzeitlich können gecachte Seiten erscheinen.

## Dokumentation und später

README und CLAUDE.md werden wie oben aktualisiert; ein separates Changelog ist nicht vorhanden und nicht geplant. Die PR beschreibt die Entfernung und die Verifizierung.

**Later:** Optionale Weiterleitungen von alten `/apps/`-URLs auf das Profil nur auf späteres ausdrückliches Verlangen.
