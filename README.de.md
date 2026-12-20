# FixSomeBits SMTPOAuth2Proxy

[English](README.md) · **Deutsch**

Ein kleines Windows-Programm im Infobereich der Taskleiste. Damit können
E-Mail-Programme und Geräte, die nur die einfache SMTP-Anmeldung mit
Benutzername und Passwort kennen – Scanner und Drucker mit „Scan to E-Mail“,
NAS-Geräte, Backup- und Überwachungssoftware, eigene Anwendungen –, über
**Microsoft 365 / Outlook.com** und **Google Workspace / Gmail** senden, die
inzwischen eine Anmeldung per **OAuth2** verlangen.

Das Gerät spricht wie bisher mit einem lokalen SMTP-Server; der Proxy meldet
sich per OAuth2 (XOAUTH2) beim echten Mailserver an, hält das Zugriffstoken
aktuell und leitet die Nachricht über eine eigene TLS-Verbindung weiter.

## Funktionen

- Ein lokaler SMTP-Anschluss je Konto (Adresse und Port frei wählbar), mit
  eigenem lokalem Passwort für das Gerät
- OAuth2-Anmeldung mit PKCE im Browser, automatische Tokenerneuerung;
  Microsoft 365, Google und benutzerdefinierte OAuth2-Anbieter
- Alle Geheimnisse (Client-Geheimnisse, lokale Passwörter, Tokens,
  Webhook-URLs) mit der Windows-DPAPI verschlüsselt gespeichert
- Traymenü mit dem Zustand jedes Kontos, Kontoeinstellungen, erweiterten
  Einstellungen und Autostart
- Eingebaute Test-E-Mail (mit Prüfung von „Senden als“ für freigegebene
  Postfächer) und Verbindungstest
- Benachrichtigungen: ntfy (Push aufs Handy), Telegram-Bot, Webhooks (Teams
  Workflows, Slack, Discord, Home Assistant, n8n, ...), eigener Befehl und ein
  Heartbeat für Überwachungsdienste (healthchecks.io, Uptime Kuma, ...)
- Ausführliches Protokoll mit wählbarer Detailstufe, das nie unbegrenzt wächst
- Oberfläche und Anleitung auf Deutsch und Englisch (automatisch oder im
  Traymenü gewählt); das Protokoll bleibt immer Englisch

> **Hinweis zu ntfy (Stand Dezember 2026):** Bei ntfy.sh gehen zurzeit viele
> Push-Nachrichten in einem stündlich wiederkehrenden Zeitfenster verloren
> (etwa Minute 55 bis 23), verursacht durch eine Begrenzung bei Firebase – auf
> dem iPhone läuft jede Nachricht von ntfy.sh darüber. Die Nachrichten werden
> angenommen (HTTP 200) und erscheinen beim Öffnen der App, es kommt aber kein
> Push an. Verwenden Sie vorerst Telegram als Hauptkanal. Einzelheiten:
> [ntfy issue 2249](https://github.com/binwiederhier/ntfy/issues/2249)

## Bilder

<p align="center">
  <img src="docs/screenshots/tray-menu_de.png" alt="Traymenü" width="292"><br>
  <em>Traymenü: Zustand der Konten, Einstellungen, Protokoll</em>
</p>

<p align="center">
  <img src="docs/screenshots/account-settings_de.png" alt="Kontoeinstellungen" width="800"><br>
  <em>Kontoeinstellungen: alle Konten mit lokalem Anschluss, Server und Zustand</em>
</p>

<table>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/add-account_de.png" alt="Konto anlegen" width="380"><br><em>Ein Konto anlegen (Vorgabe Microsoft 365)</em></td>
    <td align="center" valign="top"><img src="docs/screenshots/notifications_de.png" alt="Benachrichtigungen" width="420"><br><em>Benachrichtigungen: ntfy, Telegram, Webhook, Befehl, Heartbeat</em></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/advanced-settings_de.png" alt="Erweiterte Einstellungen" width="420"><br><em>Erweiterte Einstellungen mit Erklärung zu jedem Wert</em></td>
    <td align="center" valign="top"><img src="docs/screenshots/about_de.png" alt="Über-Fenster" width="380"><br><em>Über-Fenster</em></td>
  </tr>
</table>

## Installation

Die ZIP-Datei von der Seite [Releases](../../releases/latest) herunterladen, in
einen Ordner entpacken, in den Ihr Windows-Benutzer schreiben darf (z. B.
`C:\Tools`, nicht `C:\Programme`), und `SMTPOAuth2Proxy.exe` starten. Eine
Installation ist nicht nötig.

## Voraussetzungen

- Windows 10/11 oder Windows Server 2019/2022/2025 mit Desktopdarstellung
- Windows PowerShell (in Windows enthalten) – für die TLS-Verbindung
- Eine App-Registrierung bei Microsoft Entra ID oder Google Cloud (Anleitung
  Schritt für Schritt in der Dokumentation)

## Dokumentation

Die vollständige Anleitung – Einrichtung, App-Registrierung bei Microsoft und
Google, Einstellungen im Gerät, Test-E-Mail, Protokoll, Benachrichtigungen, alle
Einstellungen und der Ausblick – steht in **[LIESMICH.txt](LIESMICH.txt)**
(englisch: [README.txt](README.txt)).

Wie das Programm kompiliert wird, steht in der [englischen README](README.md#building).

## Lizenz

Apache License 2.0 – siehe [`LICENSE.txt`](LICENSE.txt) und [`NOTICE.txt`](NOTICE.txt).

Das Projekt beruht auf dem Konzept und Aufbau von
[email-oauth2-proxy](https://github.com/simonrob/email-oauth2-proxy) von Simon
Robinson (Apache License 2.0). SMTPOAuth2Proxy ist eine eigenständige Umsetzung
in AutoIt, beschränkt auf SMTP.

Große Teile des Codes entstanden zusammen mit Claude (Anthropic) als
Programmierhilfe.

## Haftungsausschluss

Diese Software wird unentgeltlich als privates, nicht-kommerzielles Projekt
bereitgestellt, **ohne Gewähr** für Fehlerfreiheit, Eignung für einen bestimmten
Zweck oder ununterbrochenen Betrieb. Die Nutzung erfolgt auf eigenes Risiko;
legen Sie vor dem Einsatz Datensicherungen an. Der Autor haftet nur für Vorsatz
und grobe Fahrlässigkeit (§§ 521, 523, 524 BGB); zwingende gesetzliche Haftung
bleibt unberührt. Ergänzend gelten die Abschnitte 7 und 8 der Apache License 2.0.

## Kontakt

fixsomebits ist ein privates, nicht-kommerzielles Hobbyprojekt.
Website: [www.fixsomebits.net](https://www.fixsomebits.net) · E-Mail: [info@fixsomebits.net](mailto:info@fixsomebits.net)
