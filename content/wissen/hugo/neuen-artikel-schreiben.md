---
title: "Einen neuen Artikel schreiben"
date: 2026-11-17
tags: ["hugo", "meta"]
summary: "So entsteht ein neuer Blog-Beitrag oder Wissensartikel auf dieser Seite, inklusive Hinweisboxen und Tabellen."
tldr:
  - "Blog-Beitrag: `hugo new content blog/mein-thema.md`"
  - "Wissensartikel: `hugo new content wissen/<thema>/mein-artikel.md`"
  - "`draft: true` entfernen, committen, pushen: fertig."
---

## Blog-Beitrag

```sh
hugo new content blog/mein-thema.md
```

## Wissensartikel

Jedes Thema ist ein Ordner unter `content/wissen/`. Ein neuer Artikel:

```sh
hugo new content wissen/hugo/mein-artikel.md
```

Danach `draft: true` entfernen, committen und pushen. Die Seite wird automatisch neu gebaut.

## Bausteine im Artikel

### Kurz gesagt

Das Feld `tldr` im Front Matter erzeugt die Box „Kurz gesagt“ am Anfang des Artikels. Es kann eine Liste oder ein einzelner Satz sein.

### Hinweisboxen

Hinweisboxen sind normale Markdown-Zitate mit einer Markierung in der ersten Zeile:

```markdown
> [!TIP]
> Text der Box.
```

> [!TIP]
> So sieht ein Tipp aus.

> [!WARNING]
> Und so eine Warnung.

| Markierung       | Überschrift |
|------------------|-------------|
| `[!NOTE]`        | Hinweis     |
| `[!TIP]`         | Tipp        |
| `[!IMPORTANT]`   | Wichtig     |
| `[!WARNING]`     | Achtung     |
| `[!CAUTION]`     | Vorsicht    |

Eine eigene Überschrift geht so: `> [!TIP] Meine Überschrift`.

### Inhaltsverzeichnis

Ab zwei Zwischenüberschriften erscheint automatisch ein Inhaltsverzeichnis, auf großen Bildschirmen links neben dem Text.
