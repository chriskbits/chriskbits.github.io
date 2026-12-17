---
title: "ASUS TPM-M R2.0: Firmware über die EFI Shell aktualisieren"
date: 2026-12-17
tags: ["tpm", "uefi", "asus", "hardware"]
summary: "Schritt für Schritt vom USB-Stick bis zum geflashten Infineon-TPM, inklusive der typischen Stolpersteine „no mapping“ und Fehler 0xE0295507."
tldr:
  - "BitLocker und Windows Hello vorher abschalten bzw. Laufwerke entschlüsseln."
  - "Im BIOS **Security Device Support** auf `Disable`, **Launch CSM** auf `Disabled`, **OS Type** auf `Other OS`."
  - "In der EFI Shell: `map -r`, `fs0:`, in den Tool-Ordner wechseln, erst `-info`, dann `-update tpm20-emptyplatformauth`."
  - "Fehler `0xE0295507` heißt: Das BIOS hat das TPM noch initialisiert. Es gibt keinen anderen Update-Modus, nur den TPM-Support im BIOS wirklich abschalten."
---

Das ASUS TPM-M R2.0 ist ein steckbares TPM-2.0-Modul (13 Pin) mit Infineon-Chip (SLB 9665). Die Firmware wird mit Infineons Tool `TPMFactoryUpd` aktualisiert, am zuverlässigsten aus der EFI Shell heraus. Die Anleitung von ASUS ist knapp; dieser Artikel sammelt den kompletten Ablauf und die Fehler, auf die man unterwegs typischerweise stößt. Anlass war ein ROG Crosshair VIII (X570); die Schritte gelten aber für die meisten ASUS-Boards.

> [!CAUTION]
> Ein Firmware-Update setzt das TPM zurück. Alles, was am TPM hängt, ist danach weg: BitLocker-Schlüssel, Windows-Hello-PIN, ggf. virtuelle Smartcards. **Vorher BitLocker anhalten oder entschlüsseln** und die Wiederherstellungsschlüssel griffbereit haben.

## Vorbereitung

### Firmware-Paket besorgen

Das offizielle Paket gibt es auf der [ASUS-Supportseite des TPM-M R2.0](https://www.asus.com/support/). Es enthält `TPMFactoryUpd.efi` (EFI-Variante), die Windows-Variante und mehrere `.BIN`-Dateien, jeweils für einen bestimmten Ausgangsstand, z. B.:

```text
TPM20_5.51.2098.0_to_TPM20_5.63.3144.0.BIN
TPM20_5.61.2785.0_to_TPM20_5.63.3144.0.BIN
```

Welche Datei passt, hängt von der aktuell installierten Version ab. Die steht in Windows unter `tpm.msc` („Herstellerversion“) oder in PowerShell:

```powershell
Get-Tpm | Select-Object ManufacturerVersion, ManufacturerVersionFull20
```

> [!NOTE]
> Im ROG-Forum wird berichtet, dass in der ASUS-Anleitung beim Dateinamen ein „T“ fehlt. Den Namen also nicht abtippen, sondern in der EFI Shell mit `dir` nachsehen und exakt übernehmen.

Neuere Firmware als die von ASUS angebotene wird im [Win-Raid-Forum](https://winraid.level1techs.com/t/request-latest-firmware-for-asus-tpm-m-r2-0-module-13-pin/99877) geteilt, dort samt fertigem USB-Paket mit `.nsh`-Skripten. Das ist eine Community-Quelle, keine offizielle Verteilung: Readme und Thread vorher lesen.

### USB-Stick

- Formatiert als **FAT32** (die EFI Shell liest kein NTFS/exFAT), am besten mit nur einer Partition.
- Paket entpacken; `TPMFactoryUpd.efi` und die `.BIN`-Datei müssen im selben Ordner liegen.
- Wenn das Board keine eingebaute Shell anbietet: eine `Shell.efi` (x64) als `\EFI\Boot\BOOTX64.EFI` auf den Stick legen, dann bootet er direkt in die Shell.

### In Windows

1. BitLocker anhalten bzw. entschlüsseln: `manage-bde -status` zeigt den Stand.
2. Windows Hello (PIN/Gesicht) entfernen, damit Windows das TPM nicht mehr aktiv benutzt.

## BIOS einstellen

Ins BIOS mit `Entf`, mit `F7` in den Advanced Mode. Laut ASUS-Handbuch zum Modul:

| Menü | Einstellung | Wert |
|------|-------------|------|
| Advanced > Trusted Computing | Security Device Support | `Disable` |
| Boot > CSM | Launch CSM | `Disabled` |
| Boot > Secure Boot | OS Type | `Other OS` |

Auf AMD-Boards wie dem Crosshair VIII gibt es zusätzlich **Advanced > AMD fTPM Configuration > TPM Device Selection**. Dort muss **Discrete TPM** stehen, sonst spricht das Tool gar nicht mit dem Steckmodul.

> [!IMPORTANT]
> **Security Device Support = Disable ist der entscheidende Punkt.** Ist der TPM-Support im BIOS aktiv, initialisiert das UEFI das TPM bei jedem Start und setzt dabei ein zufälliges Passwort für die Platform-Hierarchie (*platformAuth*). Das Update-Tool kann dann nicht flashen und bricht mit `0xE0295507` ab (siehe unten). Mit deaktiviertem Support bleibt platformAuth leer.

Mit `F10` speichern. Die Shell dann am besten über das Bootmenü (`F8`) starten, entweder „UEFI: <USB-Stick>“ oder den Eintrag für die eingebaute Shell. Im Forum wird berichtet, dass der Start über `F8` zuverlässiger ist als über den Shell-Knopf im BIOS.

## Update in der EFI Shell

### Zum Stick wechseln

```text
map -r
fs0:
dir
```

`map -r` listet alle erkannten Dateisysteme neu auf. Der Stick ist nicht zwingend `fs0:`. Steht dort die falsche Platte, der Reihe nach `fs1:`, `fs2:` usw. probieren, bis `dir` die Update-Dateien zeigt. Dann in den Ordner mit `TPMFactoryUpd.efi` wechseln (der Pfad hängt vom Paket ab):

```text
cd <Ordner>\<Unterordner>
dir
```

### Erst prüfen

```text
TPMFactoryUpd.efi -info
```

Die Ausgabe zeigt Chip, aktuelle Firmware-Version und Zustand. Wichtig ist die Zeile zu **platformAuth**: Dort muss `Empty Buffer` stehen. Steht dort etwas anderes, braucht man gar nicht weiterzumachen, siehe [Fehler 0xE0295507](#fehler-0xe0295507-platformauth-is-not-the-empty-buffer).

Wer vorsichtig ist, macht zusätzlich einen Probelauf ohne zu flashen:

```text
TPMFactoryUpd.efi -update tpm20-emptyplatformauth -firmware TPM20_5.51.2098.0_to_TPM20_5.63.3144.0.BIN -dry-run
```

### Flashen

```text
TPMFactoryUpd.efi -update tpm20-emptyplatformauth -firmware TPM20_5.51.2098.0_to_TPM20_5.63.3144.0.BIN
```

Den Dateinamen an die eigene Ausgangsversion anpassen. **Während des Updates nicht ausschalten.** Danach mit `-info` die neue Version kontrollieren, mit `reset` neu starten.

### Als Skript (.nsh)

Ein `.nsh`-Skript ist nur eine Textdatei mit Shell-Befehlen. Im selben Ordner wie das Tool, z. B. als `update.nsh` (in Notepad unter „Alle Dateien“ speichern, sonst wird `.nsh.txt` daraus):

```text
@TPMFactoryUpd.efi -info
@TPMFactoryUpd.efi -update tpm20-emptyplatformauth -firmware TPM20_5.51.2098.0_to_TPM20_5.63.3144.0.BIN
```

In der Shell dann einfach `update.nsh` eingeben. Das `@` unterdrückt nur die Ausgabe der Befehlszeile. Liegen im Paket schon mehrere Skripte (`1.nsh`, `2.nsh`), die nicht benötigten löschen, damit man nicht versehentlich das falsche startet.

## Nach dem Update

1. Im BIOS **Security Device Support** wieder auf `Enable`, OS Type wieder auf `Windows UEFI Mode`, TPM Device Selection auf `Discrete TPM` lassen.
2. Windows starten, `tpm.msc` bzw. `Get-Tpm` prüfen. Das TPM ist leer und wird von Windows neu bereitgestellt.
3. BitLocker wieder fortsetzen bzw. verschlüsseln, Windows Hello neu einrichten.

> [!NOTE]
> Direkt nach dem Update können `Get-Tpm` und `tpm.msc` unterschiedliche Versionen anzeigen. Nach einem weiteren Neustart passt es normalerweise.

## Fehlerbehebung

### „Cannot open current directory – no mapping“

Die Shell „steht“ auf keinem gültigen Laufwerk. Mit `map -r` neu einlesen und das Laufwerk explizit wählen (`fs0:` + Enter), erst dann `cd` oder `dir`.

Taucht der Stick gar nicht als `fsX:` auf, sondern nur als `blkX:`:

- Stick ist nicht FAT32 oder hat mehrere Partitionen: neu formatieren.
- Anderen USB-Port nehmen, idealerweise einen USB-2.0-Port direkt am Board.
- Launch CSM ist noch an: auf `Disabled` stellen.

### „Secure Boot is enabled …“

Viele ASUS-BIOS haben keinen direkten Secure-Boot-Schalter. Abgeschaltet wird es über **Boot > Secure Boot > OS Type = Other OS**.

### Fehler 0xE0295507: PlatformAuth is not the Empty Buffer

```text
Error Code: 0xE0295507
Message: TPM2.0: PlatformAuth is not the Empty Buffer. The firmware cannot be updated.
```

**Ursache:** Das UEFI hat beim Start das TPM initialisiert und ein Passwort für die Platform-Hierarchie gesetzt. Das macht das BIOS bei jedem Boot neu, nicht Windows.

**Was nicht hilft:**

- Ein anderer Update-Modus: `TPMFactoryUpd` kennt nur `tpm12-PP`, `tpm12-takeownership`, `tpm20-emptyplatformauth` und `config-file`. Einen Modus wie „nonemptyplatformauth“ gibt es nicht (`TPMFactoryUpd.efi -?` zeigt die Liste).
- „TPM löschen“ in `tpm.msc` bzw. `Clear-Tpm`: Das setzt die Besitzer-Hierarchie zurück, das Passwort der Platform-Hierarchie setzt das BIOS beim nächsten Start trotzdem wieder. Vor dem Update schadet es nicht, löst aber diesen Fehler allein nicht.

**Was hilft:**

1. **Security Device Support** unter Advanced > Trusted Computing auf `Disable` stellen (bzw. kontrollieren, dass es nach einem BIOS-Update nicht wieder an ist) und speichern.
2. Kaltstart: einmal ganz ausschalten, dann direkt per `F8` in die Shell.
3. `TPMFactoryUpd.efi -info` muss jetzt `Empty Buffer` zeigen.
4. Hilft das nicht: BIOS mit **Load Optimized Defaults** zurücksetzen, danach TPM Device Selection = Discrete TPM, Security Device Support = Disable, CSM aus, OS Type = Other OS erneut setzen. Ein Nutzer mit Crosshair VIII Dark Hero berichtet im ROG-Forum, dass erst der Reset auf Standardwerte das Modul sauber zurückgebracht hat.

> [!TIP]
> Findet sich im BIOS kein „Trusted Computing“-Menü oder lässt sich der Support nicht abschalten, ist der Windows-Weg eine Alternative: Das Paket enthält auch `TPMFactoryUpd.exe`, Aufruf als Administrator mit `TPMFactoryUpd.exe -update config-file -config TPM20_latest.cfg`. Die Voraussetzung „platformAuth leer“ gilt dort aber genauso.

## Quellen

- ASUS: [Handbuch TPM-M R2.0, Abschnitt „Updating the firmware“](https://www.manualslib.com/manual/1447187/Asus-Tpm-M-R2-0.html?page=5)
- Parameterliste von `TPMFactoryUpd`: [crass/infineon-firmware-updater](https://github.com/crass/infineon-firmware-updater)
- ROG-Forum: [ASUS Infineon TPM Firmware Update](https://rog-forum.asus.com/t5/amd-500-400-series/asus-infineon-tpm-firmware-update/td-p/784123/page/7)
- ROG-Forum: [Crosshair VIII Dark Hero cannot use discrete TPM](https://rog-forum.asus.com/t5/previous-forum/rog-crosshair-viii-dark-hero-cannot-use-discrete-tpm/td-p/892364)
- Win-Raid-Forum: [Latest Firmware for ASUS TPM-M R2.0 Module (13 PIN)](https://winraid.level1techs.com/t/request-latest-firmware-for-asus-tpm-m-r2-0-module-13-pin/99877)
