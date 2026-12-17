---
title: "Exchange Server SE: Let’s-Encrypt-Zertifikate automatisch mit win-acme"
date: 2026-12-17
tags: ["exchange", "zertifikate", "lets-encrypt", "win-acme", "powershell", "hybrid"]
summary: "Das öffentliche Exchange-Zertifikat kostenlos und ohne Handarbeit erneuern: DNS-Validierung mit eigener Validierungszone, ein Install-Skript für IIS, SMTP und Hybrid-Connectoren, Überwachung und Rückfallebene."
tldr:
  - "Zertifikatslaufzeiten sinken bis 2029 auf 47 Tage, bei Let’s Encrypt ab Februar 2027 auf 64 und ab Februar 2028 auf 45 Tage. Von Hand tauschen ist dann keine Option mehr."
  - "win-acme läuft als geplante Aufgabe auf dem Exchange-Server und erneuert alle 30 Tage, validiert per DNS (dns-01), ohne eingehende Firewall-Freigabe."
  - "Der Server darf per TSIG nur seine eigenen TXT-Einträge in einer separaten Validierungszone schreiben, CAA-Einträge binden die Namen an das eigene Let’s-Encrypt-Konto."
  - "Ein Install-Skript aktiviert das Zertifikat für IIS und SMTP, lässt das selbstsignierte interne Transportzertifikat stehen und aktualisiert bei Hybrid die Connectoren ohne HCW."
---

Die Laufzeit öffentlicher TLS-Zertifikate wird schrittweise verkürzt, branchenweit bis 2029 auf 47 Tage. Let’s Encrypt stellt [ab Februar 2027 Zertifikate mit 64 Tagen](https://letsencrypt.org/2026/10/07/64-day-certs.html) und ab Februar 2028 mit 45 Tagen Laufzeit aus. Ein manueller Zertifikatstausch auf dem Exchange-Server wird damit zur Daueraufgabe und zum Betriebsrisiko.

Dieser Artikel beschreibt, wie ein einzelner Exchange Server SE sein öffentliches Zertifikat automatisch und kostenlos von Let’s Encrypt bezieht. Dafür läuft der ACME-Client [win-acme](https://win-acme.com) als geplante Aufgabe auf dem Server, und ein PowerShell-Skript aktiviert jedes neue Zertifikat in Exchange. Das Verfahren lässt sich auf andere Windows-Server übertragen.

> [!WARNING]
> Das Install-Skript unten ist ein sorgfältig aus der Dokumentation abgeleitetes Muster, aber kein in vielen Umgebungen erprobtes Werkzeug. Vor dem Produktiveinsatz in einer Testumgebung durchspielen, insbesondere die Punkte unter [Funktionsprüfung](#8-funktionsprüfung).

## Sicherheitskonzept

Die Lösung soll keine neue Angriffsfläche schaffen:

- **Keine eingehende Freigabe:** Den Besitz der Domain weist win-acme per DNS nach (dns-01), nicht über HTTP auf Port 80.
- **Minimale DNS-Rechte:** Der Exchange-Server darf nur die TXT-Einträge für seine eigenen Namen in einer separaten Validierungszone schreiben. Auf die produktive Zone hat er keinen Zugriff.
- **CAA-Einträge:** Nur das eigene Let’s-Encrypt-Konto kann Zertifikate für die Exchange-Namen erhalten, und nur per DNS-Validierung.
- **Schlüssel bleibt auf dem Server:** Der private Schlüssel ist nicht exportierbar und verlässt den Server nicht.
- **Fehler fallen auf:** Fehlgeschlagene Erneuerungen meldet win-acme per E-Mail, zusätzlich überwacht das Monitoring die Restlaufzeit.

## Voraussetzungen

- Öffentlich auflösbare DNS-Zone für die Validierung, auf einem DNS-Server oder bei einem Provider, der Updates per TSIG-Schlüssel ([RFC 2136](https://www.win-acme.com/reference/plugins/validation/dns/rfc2136)) oder per API mit Rechten nur auf diese Zone erlaubt. Die Befehle unten gehen von RFC 2136 aus. Für Azure DNS, Cloudflare und andere Anbieter bringt win-acme eigene Validierungs-Plugins mit.
- Ausgehender Zugriff (ggf. über den Proxy) auf `acme-v02.api.letsencrypt.org` und `acme-staging-v02.api.letsencrypt.org`, bei TSIG zusätzlich TCP/UDP 53 zum DNS-Master.
- Funktionierende Zeitsynchronisation, da TSIG Anfragen mit abweichender Uhrzeit ablehnt.
- Vollständige Liste aller Namen, die Clients nutzen (z. B. `mail`, `autodiscover`). Die internen URLs der Exchange-Dienste verwenden dieselben öffentlichen Namen (Split-DNS), denn das Zertifikat enthält keine internen Namen.
- Exchange Server SE mit aktuellem CU und Sicherheitsupdate.
- Lokale Administrator- und Exchange-Organisationsrechte für die Einrichtung.

Nicht abgedeckt sind Edge-Transport-Server sowie Load Balancer oder Reverse Proxys, die TLS selbst terminieren. Sie brauchen eine eigene Zertifikatsbereitstellung.

In allen Beispielen stehen `contoso.com`, `EXCH01` und `192.0.2.53` (DNS-Master) als Platzhalter.

## Einrichtung

### 1. DNS vorbereiten

Die Validierungszone `acme-validation.contoso.com` wird angelegt und aus der produktiven Zone heraus delegiert (NS-Einträge). Die Challenge-Namen zeigen per CNAME dorthin:

```text
_acme-challenge.mail.contoso.com.          CNAME  mail.acme-validation.contoso.com.
_acme-challenge.autodiscover.contoso.com.  CNAME  autodiscover.acme-validation.contoso.com.
```

> [!NOTE]
> Läuft intern Split-DNS mit einer eigenen Zone `contoso.com`, gehören die beiden CNAME-Einträge auch dort hinein. win-acme prüft den TXT-Eintrag vor der Validierung über die internen DNS-Server.

Für den Exchange-Server gibt es einen eigenen TSIG-Schlüssel `acme-exchange` (HMAC-SHA256), der nur die TXT-Einträge seiner Namen ändern darf. Bei BIND sieht das so aus:

```text
update-policy {
    grant acme-exchange. name mail.acme-validation.contoso.com. TXT;
    grant acme-exchange. name autodiscover.acme-validation.contoso.com. TXT;
};
```

### 2. win-acme installieren

Benötigt werden die *pluggable*-Variante von win-acme und das Plugin für RFC 2136, beide von der [Download-Seite](https://www.win-acme.com/).

```powershell
# als Administrator
$dst = 'C:\Program Files\win-acme'
Expand-Archive .\win-acme.v2.x.x.x64.pluggable.zip -DestinationPath $dst
Expand-Archive .\plugin.validation.dns.rfc2136.v2.x.x.zip -DestinationPath $dst
Get-ChildItem $dst -Recurse | Unblock-File

# Konfiguration, Tresor und Skripte nur für SYSTEM und Administratoren
foreach ($dir in 'C:\ProgramData\win-acme', 'C:\ProgramData\ExchangeAcme\Logs') {
    New-Item -ItemType Directory $dir -Force | Out-Null
}
icacls 'C:\ProgramData\win-acme'     /inheritance:r /grant '*S-1-5-18:(OI)(CI)F' '*S-1-5-32-544:(OI)(CI)F'
icacls 'C:\ProgramData\ExchangeAcme' /inheritance:r /grant '*S-1-5-18:(OI)(CI)F' '*S-1-5-32-544:(OI)(CI)F'
```

Den TSIG-Schlüssel legt man im Tresor von win-acme ab: `wacs.exe` interaktiv starten, **More options → Manage secrets → Add**, Name `tsig-exchange`. So taucht er in keiner Kommandozeile und keinem Protokoll auf ([Secret-Management](https://www.win-acme.com/manual/advanced-use/secret-management)).

### 3. settings.json anpassen

In `C:\Program Files\win-acme\settings.json` werden in den vorhandenen Abschnitten diese Werte gesetzt ([Referenz](https://www.win-acme.com/reference/settings)):

```json
"Cache":         { "ReuseDays": 0, "DeleteStaleFiles": true, "DeleteStaleFilesDays": 30 },
"ScheduledTask": { "RenewalDays": 30, "RenewalDaysRange": 5, "RenewalMinimumValidDays": 10,
                   "StartBoundary": "02:00:00", "RandomDelay": "01:00:00" },
"Notification":  { "SmtpServer": "smtp-relay.contoso.local", "SmtpPort": 25,
                   "SenderAddress": "acme@contoso.com",
                   "ReceiverAddresses": [ "exchange-admins@contoso.com" ], "EmailOnSuccess": true },
"Proxy":         { "Url": "http://proxy.contoso.local:8080" }
```

Die Erneuerung läuft damit nachts zwischen 2 und 3 Uhr, denn das Install-Skript startet anschließend IIS neu. Den Proxy nur eintragen, wenn er nicht systemweit (WinHTTP) hinterlegt ist. Die geplante Aufgabe läuft als SYSTEM und sieht keine benutzerbezogenen Proxy-Einstellungen.

### 4. Install-Skript ablegen

Das Skript kommt nach `C:\ProgramData\ExchangeAcme\Exchange-LE-Install.ps1`. win-acme ruft es nach jeder Ausstellung mit dem Thumbprint des neuen Zertifikats auf. Es

- aktiviert das Zertifikat für IIS und SMTP,
- lässt das selbstsignierte Exchange-Zertifikat als internes Transportzertifikat bestehen, wie von Microsoft empfohlen,
- setzt das Zertifikat für eingehendes STARTTLS am Default-Frontend-Connector,
- aktualisiert bei Hybrid den Send-Connector und die Hybridkonfiguration,
- entfernt abgelaufene Zertifikate mit gleichem Namen,
- startet Transportdienste und IIS neu und protokolliert jeden Lauf.

Bei Exchange Hybrid wird `$UpdateHybrid = $true` gesetzt. IMAP und POP gehören nur dann in `$Services`, wenn diese Dienste genutzt werden. Ist am Default-Frontend-Connector bewusst ein anderes Zertifikat hinterlegt, vorher prüfen, ob das Überschreiben gewollt ist.

```powershell
param([Parameter(Mandatory = $true)][string]$Thumbprint)

$Services     = 'IIS,SMTP'
$UpdateHybrid = $false
$LogFile      = 'C:\ProgramData\ExchangeAcme\Logs\install-{0:yyyyMMdd}.log' -f (Get-Date)

function Write-Log([string]$Message) {
    $line = '{0:yyyy-MM-dd HH:mm:ss} {1}' -f (Get-Date), $Message
    Add-Content -Path $LogFile -Value $line; Write-Host $line
}

$ErrorActionPreference = 'Stop'
try {
    Add-PSSnapin Microsoft.Exchange.Management.PowerShell.SnapIn
    $local = $env:COMPUTERNAME
    $cert  = Get-ExchangeCertificate -Server $local -Thumbprint $Thumbprint
    Write-Log "Neu: $($cert.Subject) | $($cert.Issuer) | bis $($cert.NotAfter) | $Thumbprint"

    if ($UpdateHybrid) {
        $sc       = Get-SendConnector | Where-Object { $_.Name -like 'Outbound to Office 365*' }
        $sources  = @($sc.SourceTransportServers | ForEach-Object { $_.Name })
        $isSource = $sources -contains $local
        if ($isSource -and $sources.Count -gt 1) { throw "Send-Connector hat mehrere Quellserver: $($sources -join ', ')" }
    }

    # Aktuelles internes Transportzertifikat merken
    $internal = (Get-TransportService $local).InternalTransportCertificateThumbprint

    Enable-ExchangeCertificate -Server $local -Thumbprint $Thumbprint -Services $Services -Force
    Write-Log "Aktiviert für $Services"

    # -Force überschreibt das interne Transportzertifikat, daher das selbstsignierte wieder setzen
    if ($internal -and $internal -ne $Thumbprint) {
        $self = Get-ExchangeCertificate -Server $local -Thumbprint $internal -ErrorAction SilentlyContinue
        if ($self -and $self.IsSelfSigned -and $self.NotAfter -gt (Get-Date).AddDays(30)) {
            Enable-ExchangeCertificate -Server $local -Thumbprint $internal -Services SMTP -Force
            Write-Log "Internes Transportzertifikat beibehalten: $internal"
        } else {
            Write-Log 'WARNUNG: kein gültiges selbstsigniertes internes Transportzertifikat gefunden'
        }
    }

    # STARTTLS für eingehende Mails; bei Hybrid zusätzlich Send-Connector und Hybridkonfiguration
    # (ersetzt den HCW-Lauf bei Zertifikatswechsel, Vorgehen laut Microsoft-Dokumentation)
    $tlsName = "<I>$($cert.Issuer)<S>$($cert.Subject)"
    Get-ReceiveConnector -Server $local | Where-Object { $_.Name -like 'Default Frontend*' } |
        Set-ReceiveConnector -TlsCertificateName $tlsName
    if ($UpdateHybrid -and $isSource) {
        $sc | Set-SendConnector -TlsCertificateName $tlsName
        Set-HybridConfiguration -TlsCertificateName $tlsName
    }
    Write-Log "TlsCertificateName gesetzt: $tlsName"

    # Abgelaufene Zertifikate mit gleichem Namen entfernen
    Get-ChildItem Cert:\LocalMachine\My |
        Where-Object { $_.Subject -eq $cert.Subject -and $_.NotAfter -lt (Get-Date) } |
        ForEach-Object { Write-Log "Entferne abgelaufenes Zertifikat $($_.Thumbprint)"; Remove-Item $_.PSPath }

    if ($Services -match 'IMAP|POP') {
        Get-Service MSExchangeIMAP4, MSExchangeIMAP4BE, MSExchangePOP3, MSExchangePOP3BE -ErrorAction SilentlyContinue |
            Where-Object { $_.Status -eq 'Running' } | Restart-Service -Force
    }

    # Transportdienste und IIS neu starten (von Microsoft nach Zertifikatswechsel empfohlen)
    Restart-Service MSExchangeFrontEndTransport, MSExchangeTransport
    iisreset /noforce | Out-Null
    Write-Log 'Fertig.'; exit 0
}
catch { Write-Log "FEHLER: $($_.Exception.Message)"; exit 1 }
```

### 5. Testlauf gegen die Let’s-Encrypt-Testumgebung

Der Testlauf prüft DNS-Anbindung, Freigaben und Zertifikatsablage, ohne Exchange anzufassen:

```bat
cd /d "C:\Program Files\win-acme"
wacs.exe --baseuri https://acme-staging-v02.api.letsencrypt.org/ ^
  --source manual --host mail.contoso.com,autodiscover.contoso.com --friendlyname Exchange-Test ^
  --validationmode dns-01 --validation rfc2136 --serverhost 192.0.2.53 ^
  --tsigkeyname acme-exchange --tsigkeysecret "{vault://json/tsig-exchange}" --tsigkeyalgorithm sha256 ^
  --store certificatestore --certificatestore My ^
  --accepttos --emailaddress exchange-admins@contoso.com --notaskscheduler
```

Danach Testauftrag und Testzertifikat wieder entfernen:

```bat
wacs.exe --baseuri https://acme-staging-v02.api.letsencrypt.org/ --cancel --friendlyname Exchange-Test
powershell -c "Get-ChildItem Cert:\LocalMachine\My | Where-Object Issuer -match 'STAGING' | Remove-Item"
```

### 6. Produktive Ausstellung im Wartungsfenster

```bat
wacs.exe --source manual --host mail.contoso.com,autodiscover.contoso.com --friendlyname Exchange ^
  --validationmode dns-01 --validation rfc2136 --serverhost 192.0.2.53 ^
  --tsigkeyname acme-exchange --tsigkeysecret "{vault://json/tsig-exchange}" --tsigkeyalgorithm sha256 ^
  --store certificatestore --certificatestore My --keepexisting --acl-read "network service" ^
  --installation script --script "C:\ProgramData\ExchangeAcme\Exchange-LE-Install.ps1" ^
  --scriptparameters "'{CertThumbprint}'" ^
  --accepttos --emailaddress exchange-admins@contoso.com
```

Dabei legt win-acme auch die geplante Aufgabe für die Erneuerung an. Mit `--keepexisting` löscht win-acme ältere Zertifikate nicht selbst, das Install-Skript entfernt nur abgelaufene. Scheitert eine Aktivierung, bleibt so das bisherige Zertifikat in Betrieb.

> [!TIP]
> Auf deutschsprachigem Windows heißt das Konto für `--acl-read` gegebenenfalls `Netzwerkdienst` statt `network service`.

### 7. CAA-Einträge setzen

Die Konto-ID steht nach Schritt 6 fest. Damit werden die Namen an das eigene Konto und an die DNS-Validierung gebunden:

```text
mail.contoso.com.          CAA 0 issue "letsencrypt.org; accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/<KONTO-ID>; validationmethods=dns-01"
mail.contoso.com.          CAA 0 iodef "mailto:security@contoso.com"
autodiscover.contoso.com.  CAA 0 issue "letsencrypt.org; accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/<KONTO-ID>; validationmethods=dns-01"
autodiscover.contoso.com.  CAA 0 iodef "mailto:security@contoso.com"
```

### 8. Funktionsprüfung

```powershell
Get-ExchangeCertificate | Format-Table Thumbprint, Services, NotAfter, Subject -AutoSize
netsh http show sslcert ipport=0.0.0.0:443
& 'C:\Program Files\win-acme\wacs.exe' --list
Get-ScheduledTask -TaskName 'win-acme*' | Get-ScheduledTaskInfo
```

Zusätzlich prüfen:

- OWA, Outlook, ActiveSync und SMTP (`openssl s_client -connect mail.contoso.com:25 -starttls smtp`).
- Internes Transportzertifikat weiterhin selbstsigniert: `Get-TransportService | Format-List Name, InternalTransportCertificateThumbprint`.
- Leserecht von Netzwerkdienst auf den privaten Schlüssel (`certlm.msc`).
- Fehlerfall: Ein Skriptabbruch mit Exit-Code 1 erscheint in win-acme als Fehler und löst die Fehler-Mail aus.
- Ältere Geräte (Multifunktionsgeräte, alte ActiveSync-Clients) und Partner-Mailserver mit erzwungenem TLS. Let’s-Encrypt-Zertifikate enthalten [seit 2026 keine TLS-Client-Authentifizierung](https://letsencrypt.org/2025/05/14/ending-tls-client-authentication.html) mehr.

### 9. Überwachung

- Restlaufzeit des Zertifikats auf Port 443 und 25 im Monitoring, Alarm bei weniger als 14 Tagen.
- Certificate-Transparency-Monitoring für die eigene Domain, damit unbekannte Zertifikate auffallen.
- E-Mail von win-acme bei fehlgeschlagener Erneuerung (in Schritt 3 eingerichtet).

## Exchange Hybrid

Bei Hybrid kommen fünf Punkte dazu:

1. Der Send-Connector „Outbound to Office 365“ hat den Exchange-Server als einzigen Quellserver. Das Skript prüft das bei jeder Erneuerung.
2. Im Install-Skript steht `$UpdateHybrid = $true`.
3. Einmalig bei der Umstellung läuft der Hybrid-Assistent (HCW). Unter [Choose Exchange Hybrid Configuration](https://learn.microsoft.com/exchange/hybrid-configuration-wizard-choose-configuration-feature) nur **Update Secure Mail Certificate for connectors** wählen und das Let’s-Encrypt-Zertifikat auswählen.
4. Mailfluss in beide Richtungen testen, lokal nach Exchange Online und zurück.
5. Meldet Exchange Online `550 5.7.64 TenantAttribution`, kann das Zertifikat nicht dem Tenant zugeordnet werden. Eine mögliche Ursache ist die fehlende TLS-Client-Authentifizierung in Let’s-Encrypt-Zertifikaten. Dann die [Rückfallebene](#rückfallebene) nutzen.

### Erneuerungen ohne HCW

Für die regelmäßigen Erneuerungen ist kein HCW-Lauf nötig. Microsoft beschreibt für Zertifikate mit geändertem Aussteller ausdrücklich die Alternative, `TlsCertificateName` an Send- und Receive-Connector per PowerShell zu setzen und die Transportdienste neu zu starten ([Renew TLS certificates in an Exchange Hybrid deployment](https://learn.microsoft.com/exchange/renew-certificates-exchange-hybrid-deployment)). Genau das macht das Install-Skript. Zusätzlich hält es mit [`Set-HybridConfiguration`](https://learn.microsoft.com/powershell/module/exchangepowershell/set-hybridconfiguration?view=exchange-ps) die Hybridkonfiguration aktuell, damit spätere HCW-Läufe vom richtigen Zertifikat ausgehen. Die Connectoren in Exchange Online verweisen nur auf den Namen `mail.contoso.com` und müssen nicht angepasst werden.

> [!IMPORTANT]
> Einen unbeaufsichtigten Modus des HCW dokumentiert Microsoft nicht. Ein manueller HCW-Lauf bleibt deshalb bei der ersten Umstellung, bei einer Änderung des Zertifikatsnamens und bei sonstigen Änderungen der Hybridkonfiguration nötig. Dass die Skriptlösung greift, sollte man in der Testumgebung mit einer erzwungenen Erneuerung (`wacs.exe --renew --id <id> --force`) bestätigen.

## Andere Windows-Server

Das Verfahren passt auch für andere Windows-Server mit öffentlich erreichbaren Diensten, z. B. IIS-Webserver, Remotedesktop-Gateway oder AD FS. Je Server gilt:

- win-acme wie in Schritt 2 und 3 installieren und konfigurieren.
- Jeder Name erhält einen CNAME für `_acme-challenge` in die Validierungszone. Jeder Server bekommt einen eigenen TSIG-Schlüssel nur für seine Namen und eigene CAA-Einträge mit seiner Konto-ID.
- Die Einbindung des Zertifikats hängt vom Dienst ab:

| Dienst | Einbindung |
|--------|------------|
| IIS-Webseiten | win-acme-Plugin `--installation iis --installationsiteid <ID>`, kein eigenes Skript nötig |
| Remotedesktop-Gateway, RDP-Listener, RDS | Beispielskripte von win-acme (`ImportRDGateway.ps1`, `ImportRDListener.ps1`, `ImportRDSFull.ps1`), vor dem Einsatz prüfen |
| AD FS, SQL Server | Beispielskripte `ImportADFS.ps1` bzw. `ImportSQL.ps1`, vor dem Einsatz prüfen |
| Sonstige Dienste | Eigenes Skript nach dem Muster des Exchange-Install-Skripts |

Let’s Encrypt stellt nur Zertifikate für öffentliche Namen aus, und alle Namen werden über Certificate Transparency öffentlich. Für rein interne Server ist eine interne Zertifizierungsstelle (z. B. AD CS mit automatischer Registrierung) die bessere Wahl.

### Je Server oder zentrale Zertifikatsmaschine?

Mit mehreren Servern stellt sich die Frage, ob jeder Server seine Zertifikate selbst bezieht oder eine zentrale Maschine sie beantragt und verteilt. Beides funktioniert. Die Varianten unterscheiden sich vor allem darin, wo die privaten Schlüssel liegen und welche Rechte nötig sind.

| Kriterium | Je Server | Zentrale Zertifikatsmaschine |
|-----------|-----------|------------------------------|
| Private Schlüssel | Entstehen auf dem Server und verlassen ihn nicht | Entstehen zentral und werden als PFX verteilt |
| Folgen einer Kompromittierung | Nur die Schlüssel dieses Servers | Schlüssel aller Server, DNS-Zugang und Adminrechte auf allen Zielservern |
| Benötigte Rechte | Jeder Server verwaltet nur seine Zertifikate | Adminrechte auf allen Zielservern, also ein zusätzlicher privilegierter Zugriffsweg |
| Internet- und DNS-Zugang | Auf jedem Server, begrenzt auf ACME-API und eigene Einträge | Nur auf der zentralen Maschine |
| Ausfallsicherheit | Jeder Server erneuert unabhängig | Single Point of Failure |
| Verwaltung | Konfiguration, Protokolle, TSIG-Schlüssel und CAA je Server | Eine Stelle für alles |
| Einsatzbereich | Windows-Server, auf denen win-acme läuft | Auch Load Balancer, Reverse Proxys, Appliances |
| Aufwand | Standardfunktion von win-acme | Verteilskripte je Zielsystem mit Fehlerbehandlung |

Für einen Exchange-Server und eine überschaubare Zahl weiterer Windows-Server ist der Betrieb je Server die bessere Wahl: kein Schlüsseltransport, kein zusätzlicher privilegierter Zugriffsweg, nur Bordmittel. Eine zentrale Maschine lohnt sich bei vielen Servern, bei Servern ohne ausgehenden Internetzugang oder wenn Systeme ohne eigenen ACME-Client eingebunden werden sollen. Sie muss dann mindestens so gut geschützt sein wie der wichtigste Zielserver: eigene Verwaltungszone, Zugriff nur für Administratoren, minimale Rechte auf den Zielsystemen (für Exchange eine eingeschränkte RBAC-Rolle) und keine dauerhafte Ablage von PFX-Dateien.

## Betrieb

Im laufenden Betrieb ist kein Eingriff nötig. Die kürzeren Laufzeiten ab 2027 und 2028 deckt das Erneuerungsintervall von 30 Tagen bereits ab. Für Prüfungen und Sonderfälle:

```bat
wacs.exe --list                         &:: Renewals und nächster Termin
wacs.exe --renew --id <id> --force      &:: Erneuerung sofort auslösen
wacs.exe --revoke --id <id>             &:: Zertifikat widerrufen (bei Kompromittierung)
wacs.exe --cancel --id <id>             &:: Automatik beenden
```

Protokolle liegen unter `%ProgramData%\win-acme\acme-v02.api.letsencrypt.org\Log` und `C:\ProgramData\ExchangeAcme\Logs`.

Regelmäßig zu tun:

- win-acme bei neuen Versionen aktualisieren und die Release-Hinweise lesen.
- TSIG-Schlüssel regelmäßig erneuern und im win-acme-Tresor aktualisieren.
- Bei einem neuen oder neu installierten Exchange-Server die neue Konto-ID **zuerst** im CAA-Eintrag ergänzen, sonst lehnt Let’s Encrypt die Ausstellung ab.
- Die Laufzeit des selbstsignierten internen Transportzertifikats im Blick behalten (5 Jahre).

## Rückfallebene

Das bisherige Zertifikat bleibt installiert, bis die erste automatische Erneuerung erfolgreich war. Vor der Umstellung dokumentiert man seinen Thumbprint, den des internen Transportzertifikats und die `TlsCertificateName`-Werte der Connectoren. Dann ist die Rückkehr in wenigen Minuten erledigt:

1. Automatische Erneuerung beenden: `wacs.exe --cancel --friendlyname Exchange`
2. Bisheriges Zertifikat aktivieren: `Enable-ExchangeCertificate -Thumbprint <alt> -Services IIS,SMTP -Force`
3. Selbstsigniertes Zertifikat wieder als internes Transportzertifikat setzen: `Enable-ExchangeCertificate -Thumbprint <selbstsigniert> -Services SMTP -Force`
4. `TlsCertificateName` am Default-Frontend-Connector auf den dokumentierten Wert zurücksetzen, bei Hybrid den HCW erneut ausführen und das bisherige Zertifikat wählen.
5. `iisreset`, danach OWA, Outlook und Mailfluss prüfen.

## Quellen

- [win-acme: Microsoft Exchange](https://win-acme.com/manual/advanced-use/examples/exchange)
- [win-acme: Kommandozeile](https://www.win-acme.com/reference/cli)
- [win-acme: settings.json](https://www.win-acme.com/reference/settings)
- [win-acme: DNS-Validierung per RFC 2136](https://www.win-acme.com/reference/plugins/validation/dns/rfc2136)
- [win-acme: Secret-Management](https://www.win-acme.com/manual/advanced-use/secret-management)
- [Microsoft Learn: Enable-ExchangeCertificate](https://learn.microsoft.com/powershell/module/exchangepowershell/enable-exchangecertificate?view=exchange-ps)
- [Microsoft Learn: Renew TLS certificates in an Exchange Hybrid deployment](https://learn.microsoft.com/exchange/renew-certificates-exchange-hybrid-deployment)
- [Microsoft Learn: Choose Exchange Hybrid Configuration](https://learn.microsoft.com/exchange/hybrid-configuration-wizard-choose-configuration-feature)
- [Microsoft Learn: Set-HybridConfiguration](https://learn.microsoft.com/powershell/module/exchangepowershell/set-hybridconfiguration?view=exchange-ps)
- [Microsoft Learn: Selection of Outbound Anonymous TLS Certificates](https://learn.microsoft.com/exchange/mail-flow/mail-routing/outbound-anonymous-tls-certificate-selection)
- [Microsoft Learn: 550 5.7.64 TenantAttribution](https://learn.microsoft.com/exchange/troubleshoot/connectors/relay-access-denied-smtp)
- [Let’s Encrypt: 64-Day Certificate Lifetimes Coming Feb 2027](https://letsencrypt.org/2026/10/07/64-day-certs.html)
- [Let’s Encrypt: Ending TLS Client Authentication Certificate Support in 2026](https://letsencrypt.org/2025/05/14/ending-tls-client-authentication.html)
