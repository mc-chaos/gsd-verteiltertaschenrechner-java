# Requirements — Verteilter Taschenrechner (Java)

## v1 Requirements

### Eingabe & Validierung (INPUT)
- [ ] **INPUT-01**: Anonymer Nutzer kann in der WebUI zwei Ganzzahlen eingeben
- [ ] **INPUT-02**: Anonymer Nutzer kann einen Operator aus `{+`, `-`, `*`, `/}` auswählen
- [ ] **INPUT-03**: Ungültige Eingaben (keine Ganzzahl, fehlender Wert, unbekannter Operator) werden mit einer sichtbaren Fehlermeldung abgewiesen
- [ ] **INPUT-04**: Jeder Operand gleich `0` wird für alle Operatoren abgewiesen (auch `5+0`, `5*0`, `0/5`) — Frontend und Backend validieren unabhängig

### Kommunikation & Verarbeitung (FLOW)
- [ ] **FLOW-01**: WebUI ist eine statische Seite und wird über nginx ausgeliefert
- [ ] **FLOW-02**: WebUI spricht per REST-API mit dem Frontend (Spring Boot)
- [ ] **FLOW-03**: Frontend nimmt Berechnungen entgegen und antwortet asynchron mit `202 Accepted` + `requestId`
- [ ] **FLOW-04**: Frontend leitet den Berechnungsauftrag asynchron per SOAP an das Backend (Spring Boot) weiter
- [ ] **FLOW-05**: Backend berechnet das Ergebnis mit Integer-Arithmetik; Division ist Java-Integer-Division (truncation toward zero)
- [ ] **FLOW-06**: Backend schreibt jedes Ergebnis in PostgreSQL und publiziert es in ActiveMQ
- [ ] **FLOW-07**: Frontend liest Ergebnisse asynchron aus ActiveMQ und aus PostgreSQL
- [ ] **FLOW-08**: WebUI zeigt das aus der MQ stammende Ergebnis der aktuellen Berechnung unter der Berechnung an (Polling)
- [ ] **FLOW-09**: WebUI zeigt die letzten 10 Ergebnisse aus der DB als Historie an

### Betrieb (OPS)
- [ ] **OPS-01**: Gesamtsystem ist lokal per `podman-compose` als Container-Stack lauffähig (nginx, Frontend, Backend, PostgreSQL, ActiveMQ)
- [ ] **OPS-02**: Öffentliches GitHub-Repo `gsd-verteiltertaschenrechner-java` als `origin/main`; Änderungen an `main` ausschließlich per Pull Request

### Qualität & Dokumentation (QUAL)
- [ ] **QUAL-01**: E2E-Tests mit Robot Framework + Playwright decken jede oberflächenrelevante Funktion positiv, negativ und funktionsübergreifend ab
- [ ] **QUAL-02**: Jeder UI-Button ist mit Positiv- und Negativtests geprüft
- [ ] **QUAL-03**: Für jeden ADR/PDR existiert mindestens ein E2E-Test (M5-Regel)
- [ ] **QUAL-04**: `README.md` und `docs/` mit umfassender Dokumentation (inkl. ADR/PDR, Architektur, Spezifikation, Teststrategie) sind vorhanden
- [ ] **QUAL-05**: Projektmanagement erfolgt über Backlog.md (Meilensteine, Epics, User Stories, Tasks) nach `docs/templates/meilensteine.md` und `docs/templates/planung.md`

## v2 Requirements (deferred)

- [ ] SSE/WebSocket statt Polling für Echtzeit-Ergebnisanzeige
- [ ] Konfigurierbare Historie-Länge über UI

## Out of Scope

- Authentifizierung/Autorisierung — anonymer Nutzer; M8 wird explizit gestrichen
- Dezimal-/Bruchrechenergebnisse — Integer-Arithmetik ist vorgegeben
- Produktivbetrieb / horizontale Skalierung / Security-Hardening über Lernziel hinaus
- Native Mobile-App
- Direktiven-Meilenstein Mx — nur bei expliziten neuen Direktiven

## Traceability

| Requirement | Phase / Meilenstein |
|-------------|---------------------|
| INPUT-01..04 | Phase 2 / M1–M2 |
| FLOW-01..09 | Phase 1 / M1–M3 |
| OPS-01..02 | Phase 1 / M0–M1, M7 |
| QUAL-01..03 | Phase 3 / M5 |
| QUAL-04..05 | Phase 4 / M0, M6 |
