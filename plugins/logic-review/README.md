# logic-review

Claude-Code-Plugin für ein Multi-Agent-Code-Review, das ausschließlich **Logikfehler** sucht
(Code läuft, tut aber das Falsche) und nur **P1–P3** meldet. Es ändert nie Code.

## Ablauf

```
/logic-review:review [pfad]
        │
        ▼
Phase 1  Repo anschauen (Orchestrator selbst)
         Stack, Einstiegspunkte, Ausschlüsse, Hot Spots → REPO BRIEF
        │
        ▼
Phase 2  10 Reviewer-Agents, je eine Linse, max. 5 gleichzeitig
         Welle 1: L01–L05  ─┐  warten bis alle 5 fertig
         Welle 2: L06–L10  ─┘
        │
        ▼
Phase 2b Konsolidieren: filtern, Duplikate zusammenführen, IDs F-01…
        │
        ▼
Phase 3  3 Validator-Agents parallel, jeder prüft jedes Finding
         TRACER (nachvollziehen) · SKEPTIC (widerlegen) · IMPACT (Schwere)
        │
        ▼
Phase 3b Mehrheitsentscheid: ≥2× CONFIRMED → Bericht, ≥2× REFUTED → verworfen,
         sonst „umstritten“
        │
        ▼
Phase 4  Bericht im Chat, sortiert nach P1 / P2 / P3
```

## Die 10 Linsen

| Linse | Fokus |
|-------|-------|
| L01 | Kontrollfluss & Bedingungen |
| L02 | Grenzen & Off-by-one |
| L03 | Null, leere & fehlende Werte |
| L04 | Fehlerbehandlung & Fehlerpfade |
| L05 | Zustand, Mutation & Datenfluss |
| L06 | Nebenläufigkeit, Async & Reihenfolge |
| L07 | Arithmetik, Zahlen, Typen & Zeit |
| L08 | Collections, Iteration & Transformationen |
| L09 | Verträge zwischen Komponenten & APIs |
| L10 | Fachregeln & Spezifikationstreue |

## Schweregrade

In diesem Plugin ist **P1 die höchste Stufe**, es gibt kein P0 und kein P4.

- **P1** – falsches Verhalten auf normalem, häufig genutztem Pfad; stiller Datenverlust;
  Absturz/Hänger einer Kernfunktion bei normaler Eingabe.
- **P2** – falsches Verhalten unter plausiblen, aber selteneren Bedingungen (Randfälle,
  Fehler-/Retry-Pfade, bestimmte Konfigurationen, Timing).
- **P3** – echter Logikfehler mit begrenzter Wirkung (seltener Randfall, falsche Meldung/Metrik).
- Alles darunter (Stil, Nits, rein theoretische Probleme) wird nicht gemeldet.

## Struktur

```
logic-review/
├── .claude-plugin/plugin.json
├── agents/
│   ├── logic-reviewer.md     # Reviewer, 10 Linsen, Ausgabeformat, Severity-Rubrik
│   └── logic-validator.md    # Validator, 3 Rollen, Verdicts
├── skills/review/SKILL.md    # Orchestrierung der Phasen 1–4
└── README.md
```

## Installation

Lokal testen, ohne zu installieren:

```bash
claude --plugin-dir ./plugins/logic-review
```

Dauerhaft über den mitgelieferten lokalen Marketplace (Pfad anpassen):

```bash
claude plugin marketplace add /pfad/zu/logic-review-marketplace
```

```bash
claude plugin install logic-review@logic-review-local
```

Danach eine neue Sitzung starten.

## Nutzung

Im Repository:

```
/logic-review:review
/logic-review:review src/billing
```

## Hinweise

- **Kosten:** ein Lauf startet 13 Agents (10 + 3). Bei großen Repos lohnt sich ein Pfad-Argument.
- **Modell:** die Agents erben das Standardmodell. Wer günstiger fahren will, ergänzt in den
  Agent-Dateien im Frontmatter z. B. `model: sonnet`.
- **Read-only:** Agents dürfen nur lesen und winzige, eigenständige Snippets außerhalb des Repos
  ausführen, um Sprachsemantik zu prüfen. Projekt-Code, Builds und Tests werden nie ausgeführt.
- **Datenschutz:** keine Autorennamen/E-Mails aus der Git-Historie, keine Secret-Werte in Prompts
  oder Bericht.
