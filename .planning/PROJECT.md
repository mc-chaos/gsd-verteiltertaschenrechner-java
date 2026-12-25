# Verteilter Taschenrechner (Java)

## What This Is

Ein kleines, lokal per Container lauffähiges Lehrprojekt für **agent-driven development**: ein verteilter Taschenrechner. Anonyme Nutzer geben in einer statischen WebUI zwei Ganzzahlen und einen Operator ein; die Berechnung läuft verteilt über Frontend- und Backend-Service mit asynchroner Verarbeitung über eine Message Queue. Ergebnisse werden sowohl aus der MQ (aktuelle Berechnung) als auch aus der Datenbank (Historie) in der WebUI angezeigt.

## Core Value

**Ein nachvollziehbarer End-to-End-Durchstich**: Eine eingegebene Berechnung läuft zuverlässig von der WebUI über REST → Frontend → SOAP → Backend → PostgreSQL/ActiveMQ zurück zur Anzeige — transparent, testbar und als Lernbeispiel für agent-driven development.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Anonymer Nutzer kann in der WebUI zwei Ganzzahlen und einen Operator (`+`, `-`, `*`, `/`) eingeben
- [ ] Eingaben werden validiert: nur Ganzzahlen, **kein Operand darf 0 sein** (gilt für alle Operatoren)
- [ ] WebUI wird als statische Seite über nginx ausgeliefert
- [ ] WebUI kommuniziert per REST-API mit dem Frontend (Spring Boot)
- [ ] Frontend leitet Berechnungsaufträge asynchron per SOAP an das Backend (Spring Boot) weiter
- [ ] Backend berechnet das Ergebnis (Integer-Arithmetik; Division als Java-Integer-Division/truncation toward zero)
- [ ] Backend schreibt jedes Ergebnis in PostgreSQL und publiziert es in ActiveMQ
- [ ] Frontend liest Ergebnisse asynchron aus ActiveMQ und aus PostgreSQL
- [ ] Aktuelles Berechnungsergebnis (aus MQ) wird in der WebUI unter der Berechnung angezeigt (Polling)
- [ ] Historie der letzten 10 Ergebnisse (aus DB) wird in der WebUI angezeigt
- [ ] Jeder UI-Button ist mit Positiv- und Negativtests (Robot Framework + Playwright) abgesichert
- [ ] System ist lokal mit `podman-compose` als Container-Stack lauffähig (E2E)
- [ ] README und `docs/` mit umfassender Dokumentation (inkl. ADR/PDR) sind vorhanden
- [ ] Projektmanagement erfolgt über Backlog.md (Meilensteine/EPICs/User Stories/Tasks)

### Out of Scope

- Authentifizierung/Autorisierung — bewusster Verzicht (anonymer Nutzer); M8 wird explizit gestrichen
- Dezimal-/Bruchrechnung — Integer-Arithmetik ist für das Lernziel ausreichend
- Öffentlicher Produktivbetrieb/Hardening über Lernziel hinaus — Fokus ist lokaler E2E-Durchstich
- Mobile-native App — WebUI als statische Seite reicht
- Direktiven-Meilenstein Mx — nur falls später explizite Direktiven kommen

## Context

- **Lernziel:** agent-driven development praktisch üben (kleines, aber realistisches verteiltes System).
- **Technik:** Java + Spring Boot; PostgreSQL; ActiveMQ; nginx (statische WebUI); REST (WebUI↔Frontend); SOAP (Frontend↔Backend).
- **Async-Modell (gewählt):** `POST /calculations` liefert `202 Accepted` + `requestId`; Frontend verarbeitet asynchron; UI pollt Status/Ergebnis (`GET /calculations/{requestId}`), Historie via `GET /calculations/history?limit=10`.
- **Datenfluss:** Frontend hat eigene DB-/MQ-Anbindung zum Lesen; Backend schreibt in DB und MQ.
- **Betrieb:** `podman-compose` (Container lauffähig). Öffentliches GitHub-Repo `gsd-verteiltertaschenrechner-java` als `origin/main`; Änderungen an `main` nur per PR.
- **Qualität:** E2E-Tests mit Robot Framework + Playwright; vollständige Testabdeckung; jeder UI-Button mit Positiv-/Negativtests.
- **Planungsmuster:** Backlog.md nach Meilenstein-Struktur M-1/M0–M7/M9 (M8 gestrichen), Epics/Stories/Tasks, Wellen, Planning-Gate.

## Constraints

- **Tech Stack**: Java + Spring Boot (Frontend/Backend), PostgreSQL, ActiveMQ, nginx — vorgegeben
- **Interfaces**: REST (WebUI↔Frontend), SOAP (Frontend↔Backend) — vorgegeben
- **Input-Regel**: keine `0` als Operand; nur Ganzzahlen; Operatoren `+ - * /`
- **Betrieb**: Container-lauffähig mit `podman-compose`
- **Workflow**: `origin/main` nur per PR (öffentliches GitHub-Repo)
- **Testing**: Robot Framework + Playwright; jeder UI-Button Positiv-/Negativtests; vollständige Testabdeckung
- **PM**: Backlog.md CLI als Planungs-/Task-System

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Integer-Division (truncation toward zero) | Konsistent zu Ganzzahl-Anforderung, einfach testbar/speicherbar | — Pending |
| "Keine 0" gilt für beide Operanden bei allen Operatoren | Klare, einheitliche Validierungsregel | — Pending |
| Async via 202+requestId + Polling | Einfach, robust testbar mit Robot/Playwright; passt zu MQ/async-Anforderung | — Pending |
| Frontend liest DB+MQ; Backend schreibt DB+MQ | Entspricht Vorgabe; klare Verantwortlichkeit | — Pending |
| M8 (Auth & Security) gestrichen | Keine Authentifizierung im Scope (anonymer Nutzer) | — Pending |
| main nur per PR | Schutz des Hauptzweigs; sauberer Lern-Workflow | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-25 after initialization*
