# Corgent Hilfe: Regeln für Inhalte

Mintlify-Seite unter https://corgent.ai/docs. Seiten sind MDX mit YAML-Frontmatter
(`title`, `description`, `icon` aus Lucide), Konfiguration in `docs.json`. Ein Push auf
`main` geht sofort live.

## Zwei Sprachen

- Englisch ist Standard und liegt im Wurzelordner (`/docs/...`), Deutsch liegt unter `de/`
  (`/docs/de/...`). Beide haben dieselben englischen Slugs und dieselbe Struktur.
- Jede Änderung in beiden Sprachen machen; neue Seiten in beiden Gruppen in `docs.json`
  eintragen (`navigation.languages`).
- Deutsche Seiten verlinken auf `/de/...`, englische auf `/...`.
- Mintlify leitet Besucher nach Browsersprache um (Dashboard: Auto-route by language,
  „Pages without a language“): Deutsch für `de`, `de-CH`, `de-AT`, sonst Englisch.
- Slugs nie umbenennen ohne Eintrag in `redirects` (Search Console kennt die Adressen).

## Quelle

Fachlich gilt `data/platform-knowledge/` im Corgent-Repo (Produktwissen, das auch die
Wissensdatenbank „Corgent“ in der App füllt). Nichts behaupten, was dort nicht steht.

## Sprache und Ton

- Deutsch mit Anrede „Sie“, Englisch mit „you“. Kurze Sätze, aktiv, ein Gedanke je Satz.
- Oberflächenbegriffe fett und genau wie in der App: **Einstellungen › Abrechnung** bzw.
  **Settings › Billing** (englische Begriffe aus `client/src/locales/en.json`).
- Überschriften im Satzstil.
- Ehrlich: sagen, was es nicht gibt oder was nicht geht.

## Begriffe

- „Chat“ (nicht Manager, nicht Assistent-Kollege), „Kollege“ (nicht Agent),
  „Aufgabe“ und „Lauf“ (nicht Vorgang, nicht Workflow), „Freigabe“, „Artefakt“ (nie
  „Dokument“ für erstellte Inhalte), „Guthaben“ (nicht Credits), „Chat-Kontingent“,
  „Verbindung“ (nicht Integration), „Organisation“.
- Englisch: chat, colleague (not agent), task and run, approval, artifact, credits,
  chat allowance, connection, organization.

## Grenzen

- Keine API, kein Widget, kein MCP-Server, keine API-Schlüssel oder Endpunkte nennen.
- Die Mobile-App nicht erwähnen.
- Der Pilot ist bezahlt. Für Plus und Business gelten die Listenpreise. Berechtigte
  Personen können in der App ein Abo abschließen und Guthaben aufladen. Die öffentliche
  Registrierung ist davon unabhängig. Für Laufzeit, Kündigung und Restguthaben gilt
  die jeweilige Pilotvereinbarung. Quelle ist `data/platform-knowledge/plaene/pilotphase.md` im Corgent-Repo.
- Keine Zusagen zu Apps oder Funktionen, die noch nicht freigegeben sind.
- Corgent ist nicht für Berufsgeheimnisträger (§ 203 StGB) bestimmt.
