# chriskbits.com

Wissenssammlung und Blog, gebaut mit [Hugo](https://gohugo.io) und ausgeliefert über GitHub Pages.

Kein Node/npm, keine Datenbank: nur Markdown, ein eigenes kleines Theme und ein Workflow.
Jeder Push auf `main` baut und veröffentlicht die Seite automatisch (Tab **Actions**).

## Einen neuen Artikel schreiben

**Blog-Beitrag** (datiert, erscheint chronologisch):

```sh
hugo new content blog/mein-thema.md
```

**Wissensartikel** (dauerhaft, nach Thema sortiert, zeigt "Zuletzt aktualisiert"):

```sh
hugo new content wissen/<thema>/mein-artikel.md
```

Ein neues Thema ist einfach ein neuer Ordner unter `content/wissen/` mit einer `_index.md`:

```markdown
---
title: "Linux"
summary: "Kurze Beschreibung des Themas."
---
```

Dann die Datei bearbeiten, `draft: true` entfernen (oder auf `false` setzen), committen und pushen.

Ohne lokales Hugo geht es auch direkt auf GitHub: im Ordner **Add file → Create new file**, Name z. B.
`content/blog/mein-thema.md`, und oben diesen Kopf einfügen:

```markdown
---
title: "Mein Thema"
date: 2026-11-17
tags: ["linux", "netzwerk"]
---

Text in Markdown …
```

### Front Matter

| Feld      | Bedeutung                                                        |
|-----------|------------------------------------------------------------------|
| `title`   | Überschrift                                                      |
| `date`    | Veröffentlichungsdatum (Blog-Reihenfolge)                        |
| `tags`    | Gemeinsame Tags für Blog und Wissen, z. B. `["hugo", "linux"]`   |
| `summary` | Optional: Untertitel unter der Überschrift, auch für Listen und Suche |
| `tldr`    | Optional: Liste für die Box „Kurz gesagt“ am Artikelanfang       |
| `draft`   | `true` = wird nicht veröffentlicht                               |

Bei Blog-Beiträgen ohne `summary` trennt `<!--more-->` den Anrisstext vom Rest.

Hinweisboxen schreibt man als Markdown-Zitat mit Markierung (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`,
`[!WARNING]`, `[!CAUTION]`):

```markdown
> [!TIP]
> Text der Box.
```

Ab zwei Zwischenüberschriften gibt es automatisch ein Inhaltsverzeichnis (auf großen Bildschirmen
klebend links neben dem Text). Lesezeit, Autorbox und „Ähnliche Artikel“ (über gemeinsame Tags)
kommen ebenfalls automatisch. Name, Rolle, Kurzbio und Profilbild für Byline und Autorbox stehen
unter `[params]` in `hugo.toml`.

Bilder: Artikel als Ordner anlegen (`content/blog/mein-thema/index.md`), Bild daneben legen und mit
`![Beschreibung](bild.jpg)` einbinden.

## Einzeiler (PowerShell) ergänzen

Die Seite `/einzeiler/` wird aus `data/einzeiler.yaml` erzeugt. Für einen neuen Einzeiler einen Block
in die passende Gruppe kopieren (direkt auf GitHub bearbeitbar):

```yaml
    - titel: Was der Befehl tut
      code: |-
        Get-Process | Sort-Object CPU -Descending
      beschreibung: Kurze Erklärung, Markdown erlaubt.
      link: https://learn.microsoft.com/powershell/module/...
```

Jeder Codeblock auf der ganzen Seite bekommt automatisch einen **Kopieren**-Knopf (`themes/chriskbits/assets/js/copy.js`).

## Lokal ansehen

[Hugo installieren](https://gohugo.io/installation/) (eine einzelne Datei), dann:

```sh
hugo server -D      # http://localhost:1313, -D zeigt auch Entwürfe
```

## Aufbau

```
content/
  blog/            Blog-Beiträge
  wissen/<thema>/  Wissensartikel nach Thema
  einzeiler.md     Einzeiler-Seite (Inhalt aus data/einzeiler.yaml)
  ueber.md         Über mich
  suche.md         Suchseite
data/einzeiler.yaml  Einzeiler für /einzeiler/
layouts/einzeiler.html  Seiten-Template der Einzeiler (bleibt bei einem Theme-Wechsel erhalten)
archetypes/        Vorlagen für neue Artikel
themes/chriskbits/ Design: Templates, CSS, Such-JavaScript (siehe README dort)
static/CNAME       Eigene Domain
hugo.toml          Konfiguration (Titel, Theme, Autor, Menü, …)
```

Inhalt und Design sind getrennt: Unter `content/` liegt nur Markdown, alles Aussehen steckt im Theme.
Die Suche läuft komplett im Browser: Hugo erzeugt `/index.json`, das Theme durchsucht ihn.

## Theme wechseln

1. Neues Theme nach `themes/<name>/` legen (z. B. als Git-Submodul) und in `hugo.toml` `theme = "<name>"` setzen.
2. Die Einstellungen unter `[params]` an das neue Theme anpassen (jedes Theme nennt sie etwas anders).
3. Mit `hugo server` prüfen.

Die Artikel müssen dafür nicht angefasst werden: Sie nutzen nur Standard-Markdown und Front Matter,
keine Shortcodes. Was ein anderes Theme nicht kennt, wird ignoriert statt den Build zu brechen:

- `tldr` und `summary` sind Front-Matter-Felder; ein anderes Theme zeigt `tldr` einfach nicht an.
- Hinweisboxen (`> [!TIP]`) sind GitHub-Markdown-Syntax; ohne passendes Theme erscheinen sie als normales Zitat.
- Die Suchseite braucht ein Theme mit `search`-Layout, sonst `content/suche.md` und den Menüpunkt entfernen.

## Wartung

- **Actions** werden von Dependabot monatlich per PR aktualisiert: einfach mergen.
- **Hugo** aktualisieren: `HUGO_VERSION` in `.github/workflows/deploy.yml` anheben.
