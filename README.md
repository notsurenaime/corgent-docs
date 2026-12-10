# Corgent Hilfe

Quelle der öffentlichen Hilfe unter <https://corgent.ai/docs> (Mintlify, Projekt `corgent`).
Jeder Push auf `main` geht sofort live.

- Konfiguration: `docs.json`
- Seiten: Englisch im Wurzelordner, Deutsch unter `de/`; Reihenfolge in `docs.json` › `navigation.languages`
- Schreibregeln: [AGENTS.md](AGENTS.md)
- Fachliche Quelle: `data/platform-knowledge/` im Corgent-Repo. Ändert sich dort etwas,
  diese Hilfe nachziehen.

## Lokal ansehen

```bash
npx mint@latest dev
```

Vor dem Push:

```bash
npx mint@latest validate
npx mint@latest broken-links
```
