# Debate Agent

[English](README.md) · **Deutsch**

Zwei KI-Agenten argumentieren für und gegen ein Thema, suchen im Web nach Belegen, und eine Jury-Instanz entscheidet, wer besser argumentiert hat.

## So funktioniert es

1. Der Orchestrator erstellt für jede Seite einen Agenten.
2. In jeder Runde lesen beide Agenten die bisherige Debatte und gehen so aufeinander ein.
3. Ein Agent entscheidet selbst, wann er Belege braucht. Dann ruft er das Werkzeug `web_search` (Tavily API) auf und stützt sein Argument auf die Treffer.
4. Nach der letzten Runde liest ein weiteres Modell den gesamten Verlauf und fällt ein Urteil.

Die Agenten nutzen Google Gemini. Ist Gemini nicht erreichbar, verwenden sie ein lokales Modell über Ollama.

**Technik:** Node.js, Express, LangChain, Gemini API, Ollama, Tavily, Jest, GitHub Actions

## Starten

```bash
cd backend
npm install
cp .env.example .env    # GEMINI_API_KEY und TAVILY_API_KEY eintragen
npm run dev             # http://localhost:3001
```

Eine Debatte starten:

```bash
curl -X POST http://localhost:3001/api/debate \
  -H "Content-Type: application/json" \
  -d '{"topic": "Remote work is better than office work", "rounds": 2}'
```

`GET /api/health` zeigt, ob der Server läuft.

## Tests

```bash
npm test
```

Die Tests ersetzen Sprachmodell und Suche durch Attrappen und brauchen deshalb keinen API-Schlüssel.

## Aufbau

```
backend/src/
  agents/debater.js            ein Agent der Debatte
  tools/search.js              Werkzeug für die Websuche
  workflows/orchestrator.js    Runden, Verlauf und Urteil
  server.js                    REST-API
```
