# Stargate Innovationhub Website

Firmenwebsite unter stargate-innovationhub.com. Reines HTML, CSS und JavaScript, ohne Framework, Build oder npm. Produkte auf der Seite: My Smoky (früher SmokeLess), My Weddy, My Wishlists.

Diese Datei liegt mit Absicht in `.claude/`: Alles im Hauptordner geht mit der Website online, Punkt-Ordner nicht.

## Mit Florian
- Antworten auf Deutsch, du-Form, einfache Sprache.
- **Ein Push auf `main` stellt die Seite sofort live** (GitHub Pages, `.github/workflows/pages.yml`). Commit, Push und Merge nur auf Florians Wort.

## Aufbau
| Ort | Inhalt |
|---|---|
| `/`, `products/`, `legal/` | Deutsch |
| `en/` | Englisch, gleicher Aufbau |
| `css/styles.css` | einziges Stylesheet |
| `js/main.js`, `js/analytics.js` | einziges JavaScript |
| `print/visitenkarten/` | Druckdaten, nicht Teil der Website |
| `_original/` | Archiv alter Seiten, nie bearbeiten |

## Regeln
- Deutsch und Englisch immer zusammen ändern.
- Pfade absolut (`/css/styles.css`), Dateinamen in kebab-case, CSS-Klassen nach BEM.
- Farben, Abstände und Schriften nur über die Variablen in `:root`. Kein `!important`, keine neuen Schriften.
- Neue Seite: ähnliche Seite als Vorlage, dann Titel, Beschreibung, `canonical`, `hreflang`, Cookie-Banner und `sitemap.xml`.
- Rechtstexte und Aussagen über die Apps nicht erfinden. Die App „SmokeLess“ heißt ab Version 4.0 „My Smoky“; die Adresse `/products/smokeless/` und die Anker `#smokeless` bleiben, weil alte Links darauf zeigen.
- `products/smokeless/reset-password.html` (DE und EN) nicht löschen oder umbenennen, ohne zu prüfen, ob noch Mails oder Apps darauf verweisen.

## Ansehen
`python3 -m http.server 8000` im Projektordner, dann `http://localhost:8000`.

## Commits
`<type>: <Beschreibung auf Deutsch>` mit `feat`, `fix`, `style`, `content`, `seo`, `docs` oder `refactor`.

## Weitere Dokumente
`IONOS_GITHUB_SETUP.md` (Domain und Hosting), `REDIRECT_PLAN.md` (Weiterleitungen). `IMPLEMENTATION_SUMMARY.md`, `NEXT_STEPS.md` und `PERFORMANCE_OPTIMIZATION.md` sind Berichte vom Januar 2026 und nennen Seiten, die es nicht mehr gibt.
