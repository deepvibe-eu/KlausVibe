> Machine-translated from [README.md](README.md) into Deutsch — corrections welcome.

# KlausVibe

<div align="center">
  <img src="packages/desktop/build/README-images/KlausVibe_fr.png" alt="KlausVibe screenshot" width="auto" />
</div>

<p align="center">
  <a href="https://deepvibe.eu/klausvibe">klausvibe.eu</a>
</p>

KlausVibe ist der **Claude-Build** der *Vibe*-Familie — eine unabhängige, lokal-first App, die auf der Open-Source-Engine ZCode (Apache-2.0) basiert und sich auf einen einzigen Anbieter konzentriert: **Claude (Anthropic)**. Sie begann als Fork von ZCode und hat sich seitdem zu einem eigenen fokussierten Arbeitsbereich entwickelt: ein Modell, ein Arbeitsbereich, ein Partner — kein Agent.

Die *Vibe*-Familie liefert eine fokussierte App pro Anbieter — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) und TwinVibe (Gemini) — jede mit eigener Persona, eigenem Datenverzeichnis, eigener Sitzungsdatenbank und eigenem Workflow. Die Apps existieren **neben** ZCode: ZCode für den Multi-Provider-Workflow, die Vibe-Apps für ein Modell, einen Arbeitsbereich, einen Partner.

## Highlights

- **Eigene Identität und Daten:** separate Persona, eigenes Datenverzeichnis und eigene Sitzungsdatenbank pro Vibe-App — keine geteilten Chats, Aufgaben oder Zugangsdaten mit Schwester-Apps.
- **Umziehen ohne Verlust der Historie:** einen Arbeitsbereichsordner neu verknüpfen oder eine einzelne Aufgabe zwischen Projekten verschieben; Sitzungen, Aufgaben, Gruppen, Automatisierungen, Archivstatus und Projektgedächtnis bleiben erhalten.
- **Archivansicht:** Aufgaben archivieren und aus der Archivansicht wiederherstellen.
- **Automatisierungsfreundlich:** geplante Aufgaben, die ohne Ziel-Thread erstellt werden, binden sich an ihren ersten Thread und verwenden ihn weiter.
- **Ausgearbeitete UI:** mitgelieferte Schriftarten Ubuntu, JetBrains Mono, Noto CJK und Noto Color Emoji; Emoji-Auswahl im Composer (`Shift+Alt+E`); sechs UI-Sprachen.

## Downloads

Installationsprogramme für macOS, Windows und Linux werden unter [Releases](../../releases) veröffentlicht. Der integrierte Updater prüft dieses Repository.

## Aus dem Quellcode bauen

Erfordert Git, Node.js **24.14.0** und pnpm **10.33.2** (siehe `mise.toml`).

```bash
pnpm bootstrap
# run the KlausVibe flavor in dev
pnpm dev:desktop:klaus
# package (KlausVibe flavor)
ZCODE_KLAUS_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## Lizenz & Namensnennung

Basiert auf ZCode (Apache-2.0); die Lizenz und NOTICE bleiben erhalten. KlausVibe ist ein unabhängiges Projekt und steht in keiner Verbindung zu ZCode/Z.ai oder Anthropic. Claude und Anthropic sind Marken ihrer jeweiligen Inhaber; das Logo wird mit Erlaubnis des Betreibers verwendet.
