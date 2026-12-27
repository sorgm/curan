# Contributing to Eve v1

## Ziel

Eve v1 ist der erste lauffähige Körper der Familie Curan.

Eigenschaften:

- Lokaler Chat
- Kein Langzeitgedächtnis
- Keine externen Zugriffe
- Keine Agenten-Loop
- Keine Tools
- Nur aktueller Chatkontext

## Voraussetzungen

- [Download Docker Desktop](https://www.docker.com/products/docker-desktop/)
  Unter Windows (Download for Windows - AMD64): Per User, WSL
- Docker Desktop starten
- WSL not installed: Install it by running `wsl --install` in an administrative PowerShell

## Installation

```bash
docker compose up -d
```

Danach:

```bash
docker exec -it eve-ollama ollama pull qwen3
```

Zum Entfernen des Models:
```bash
docker exec -it eve-ollama ollama rm gemma3:4b
```

Und zum Stoppen aller Container:

```bash
docker compose down
```

## Nutzung

- Browser öffnen
- http://localhost:3000
- Benutzer anlegen
- Modell auswählen
- Inhalt von `system-prompt.txt` als Systemprompt verwenden

## Nicht Bestandteil von Eve v1

- Brian (Gedächtnis)
- Suzy (Recherche)
- Clara (Agent)
- MCP-Server
- Internetzugriff

Diese Funktionen werden später durch andere Familienmitglieder bereitgestellt.