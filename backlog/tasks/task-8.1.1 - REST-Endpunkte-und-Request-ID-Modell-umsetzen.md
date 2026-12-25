---
id: TASK-8.1.1
title: REST-Endpunkte und Request-ID-Modell umsetzen
status: To Do
assignee:
  - '@backend'
created_date: '2026-12-25 21:29'
labels: []
milestone: m-1
dependencies: []
references:
  - docs/SPECS.md
documentation:
  - docs/architecture.md
parent_task_id: TASK-8.1
type: feature
ordinal: 22000
---

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 POST /calculations gibt 202 Accepted mit requestId zurück
- [ ] #2 GET /calculations/{requestId} und GET /calculations/history sind erreichbar
<!-- AC:END -->
