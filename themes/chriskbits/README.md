# Theme „chriskbits“

Eigenes, abhängigkeitsfreies Hugo-Theme (kein Node/npm, keine externen Fonts oder Skripte).

## Was das Theme erwartet

| Wo                   | Was                                                                 |
|----------------------|---------------------------------------------------------------------|
| Bereiche             | `content/blog/` (datiert) und `content/wissen/<thema>/` (Themen)    |
| `params.author`      | Name für Byline, Autorbox und Fußzeile                             |
| `params.description` | Untertitel in der Fußzeile, Fallback für die Meta-Beschreibung      |
| `params.authorRole`, `params.authorBio`, `params.avatar` | optional, für Byline und Autorbox |
| Menü `main`          | Navigation in Kopf- und Fußzeile                                   |
| `outputs.home` mit `JSON` | Suchindex für eine Seite mit `layout: "search"`               |
| `taxonomies.tag`     | Tags                                                                |

## Was es aus dem Inhalt liest

Nur Standard-Markdown und Front Matter, keine Shortcodes:

- `summary` als Untertitel, `tldr` (Liste oder Satz) für die Box „Kurz gesagt“
- Markdown-Alerts (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) als Hinweisboxen
- Inhaltsverzeichnis ab drei Zwischenüberschriften (für Tiefe 2–3: `markup.tableOfContents` in der Seiten-Config)

## Aufbau

```
layouts/           Seiten-Templates
layouts/_partials/ Byline, Autorbox, Karten, Avatar
layouts/_markup/   Render-Hooks für Hinweisboxen, Tabellen, Überschriften
assets/css/        main.css (Farben als Variablen oben), syntax.css (Code-Farben)
assets/js/         search.js (Suche im Browser)
```
