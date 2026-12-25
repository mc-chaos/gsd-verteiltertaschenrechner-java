---
id: TASK-8.1.2
title: 'Validierung für Ganzzahlen, Operatoren und 0-Eingaben'
status: To Do
assignee:
  - '@backend'
created_date: '2026-12-25 21:29'
labels: []
milestone: m-1
dependencies:
  - TASK-8.1.1
references:
  - docs/SPECS.md
documentation:
  - docs/architecture.md
parent_task_id: TASK-8.1
type: feature
ordinal: 23000
---

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nur Ganzzahlen und die Operatoren + - * / werden akzeptiert
- [ ] #2 Jeder Operand gleich 0 wird mit 400 Bad Request abgewiesen
- [ ] #3 Ungültige Anfragen erzeugen keine Berechnung und keinen DB-/MQ-Eintrag
<!-- AC:END -->
