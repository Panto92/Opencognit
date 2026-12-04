<div align="center">

![OpenCognit: The ADE for your coding agents.](docs/img/banner.jpg)

# OpenCognit

**Die ADE für deine Coding-Agenten.**

Claude Code, Codex, Gemini CLI, Kimi und Hermes nebeneinander, einer steuert die anderen, und jedes Ergebnis wird geprüft, bevor es in deinem Projekt landet. Lokal, mit den Abos, die du schon hast.

[![Latest release](https://img.shields.io/github/v/release/OpenCognitOS/opencognit-releases?color=d8b46a&label=release)](https://github.com/OpenCognitOS/opencognit-releases/releases/latest)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fopencognit.com%2Fstats.json&query=%24.downloads&label=downloads&color=d8b46a)](https://github.com/OpenCognitOS/opencognit-releases/releases)
[![Stars](https://img.shields.io/github/stars/Panto92/Opencognit?color=d8b46a)](https://github.com/Panto92/Opencognit/stargazers)
[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/xASbhwdaS)
[![Website](https://img.shields.io/badge/website-opencognit.com-d8b46a)](https://opencognit.com)

**[⬇ Für Linux herunterladen](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-x86_64.AppImage)** · **[⬇ Für Windows herunterladen](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-windows-setup.exe)** · [.deb](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-amd64.deb) · [Alle Releases](https://github.com/OpenCognitOS/opencognit-releases/releases) · [English](README.md)

**macOS** (Apple Silicon, Beta) — im Terminal: `curl -fsSL https://opencognit.com/install.sh | sh`

⭐ **Gefällt es dir? [Gib OpenCognit einen Stern auf GitHub](https://github.com/Panto92/Opencognit)** — so finden es andere leichter.


</div>

![Raster mit Agenten-Sessions](docs/img/grid.jpg)

> **In diesem Repository lag früher die quelloffene Agenten-Plattform OpenCognit.** Dieses Projekt ist eingestellt. Der Code bleibt unter der MIT-Lizenz im Branch [`legacy`](../../tree/legacy) verfügbar. OpenCognit geht als die hier beschriebene Desktop-App weiter. Sie ist ein kommerzielles Produkt und nicht quelloffen. Dieses Repository ist jetzt ihre öffentliche Adresse: Releases, Fehlermeldungen und Austausch.

## Was die App kann

- **Viele Agenten an einem Ort.** Echte Terminal-Sessions je CLI, in Fokus- oder Rasteransicht. Mehrere Logins je CLI (Arbeit und privat) bleiben getrennt.
- **Ein Orchestrator, der Arbeit verteilt.** Ein Agent startet andere, gibt jedem einen nummerierten Auftrag mit eigenem Dateibereich und erfährt, wenn sie berichten. Agenten können nicht außerhalb ihres Bereichs schreiben, und zwei offene Aufträge dürfen sich nicht überschneiden.
- **Guardrails, bevor etwas läuft.** Jeder Shell-Befehl eines Agenten wird gegen deine Regeln geprüft: sperren, nachfragen oder warnen. Vor Commits wird nach Schlüsseln gesucht.
- **Sehen, was passiert.** Ein Live-Graph zeigt, welcher Agent welche Datei liest oder ändert, und warnt, wenn zwei an derselben Stelle arbeiten.
- **Arbeit, die bleibt.** Sessions überleben den Neustart, Checkpoints führen zurück, geplante Aufträge und Nachtaufträge laufen im eigenen Arbeitsbaum und hinterlassen einen Bericht.
- **Dein Verbrauch, zusammengezählt.** Tokens aller CLIs aus ihren lokalen Protokollen, je Tag, Modell und Projekt.


## Ein Harness für alle Agenten

![Harness: was in jeden Agenten fließt, mit Note von A bis D](docs/img/harness.jpg)

Jede Coding-CLI bringt eigene Anweisungen, Werkzeuge und Freigaben mit. OpenCognit legt **einen Harness** darüber: dieselbe `AGENTS.md`, dieselben MCP-Server und dieselben Guardrails für jeden Agenten — und eine **Note von A bis D**, die zeigt, wenn etwas nicht stimmt: eine zu große `AGENTS.md`, Verweise auf Dateien, die es nicht mehr gibt, ein Werkzeug, das einer CLI fehlt, überholte Entscheidungen im Projektgedächtnis. Ein Klick übergibt das Aufräumen an einen Agenten.

## Ein Blick hinein

![Neuronen](docs/img/neurons.webp)

Neuronen: Jeder Agent ist ein Ring an dem Ordner, in dem er arbeitet. Impulse laufen in seiner Farbe über die Äste, wenn er eine Datei liest oder ändert.

![Der Orchestrator verteilt Aufträge und meldet, was fertig ist, was scheiterte und was du entscheiden musst.](docs/img/orchestrator.jpg)

Der Orchestrator verteilt Aufträge und meldet, was fertig ist, was scheiterte und was du entscheiden musst.

![Leitstand](docs/img/control-room.jpg)

Leitstand: was dich gerade braucht, laufende Aufträge, Ergebnisse und Konflikte auf einen Blick.

![Terminal](docs/img/terminal.jpg)

Terminal: deine eigene Shell unter den Agenten, im selben Projekt.

![Guardrails](docs/img/guardrails.jpg)

Guardrails: ein Push wartet auf deine Freigabe — oder wird im autonomen Modus sofort entschieden.

![Verbrauch](docs/img/usage.jpg)

Verbrauch: Tokens aller CLIs aus ihren lokalen Protokollen, mit API-Gegenwert.

![Vorschau](docs/img/preview.jpg)

Live-Vorschau: das Ergebnis direkt neben den Agenten.

![Atlas](docs/img/atlas.jpg)

Atlas: das Projekt als Hirnkarte, ein Lappen je Bereich. Du siehst, welcher Agent wo arbeitet und welche Bereiche sich heute geändert haben.

![Code-Graph](docs/img/code-graph.jpg)

Code-Graph: Funktionen, Aufrufe und Importe als Karte, lokal berechnet mit dem quelloffenen [Graphify](https://github.com/Graphify-Labs/graphify). Agenten fragen ihn, was von einer Funktion abhängt, bevor sie sie ändern, und jede Änderung zeigt, wer sie noch benutzt.

![Stile](docs/img/styles.jpg)

Drei Stile: OpenCognit, Graphit und Hell.

## Datenschutz

OpenCognit läuft auf deinem Rechner und nutzt die Abos, die du bei den Anbietern der CLIs schon hast. Es gibt keinen Server von uns dazwischen und keine Telemetrie. Das Ereignisprotokoll bleibt in einer lokalen Datenbank; vollständige Terminal-Ausgaben werden dort nie gespeichert. Die App selbst geht nur für eine kurze, dokumentierte Liste ins Netz: die Update-Prüfung, eine Abfrage des Paketnamens bei npm/PyPI, bevor ein Agent etwas installiert, und Funktionen, die du selbst einschaltest. Die [vollständige Liste](https://opencognit.com/docs/de/security) nennt wann, wohin und was, damit du es mit einer Firewall wie OpenSnitch oder Portmaster nachprüfen kannst.

## Preis

- **Kostenlos:** bis zu 4 Sessions gleichzeitig.
- **Vollversion:** 69 € einmalig, inklusive 12 Monaten Updates. Die Lizenz wird offline geprüft.

## Installieren

Lade den Installer für dein System aus dem [neuesten Release](https://github.com/OpenCognitOS/opencognit-releases/releases/latest):

| System | Datei |
|---|---|
| Linux | `OpenCognit-linux-x86_64.AppImage` oder `OpenCognit-linux-amd64.deb` |
| Windows | `OpenCognit-windows-setup.exe` |
| macOS (Apple Silicon, Beta) | im Terminal: `curl -fsSL https://opencognit.com/install.sh \| sh` |

Du brauchst mindestens eine der unterstützten CLIs, installiert und angemeldet. Der Einrichtungs-Assistent findet sie beim ersten Start.

## Fragen und Probleme

- **Etwas kaputt?** [Fehler melden](../../issues/new/choose).
- **Idee oder Frage?** Dafür gibt es die [Discussions](../../discussions) und den [Discord](https://discord.gg/xASbhwdaS).

## Lizenz

OpenCognit Desktop ist proprietäre Software, © OpenCognit. Das frühere quelloffene Projekt im Branch `legacy` bleibt unter der MIT-Lizenz.
