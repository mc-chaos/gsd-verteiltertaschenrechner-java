---
id: TASK-8.1
title: '[story] REST-API und asynchrone Vermittlung'
status: To Do
assignee:
  - '@backend'
created_date: '2026-12-25 21:29'
labels: []
milestone: m-1
dependencies: []
references:
  - docs/SPECS.md
parent_task_id: TASK-8
type: task
ordinal: 21000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Der Frontend-Service verbindet WebUI, SOAP-Backend, PostgreSQL und ActiveMQ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 POST /calculations antwortet mit 202 Accepted und requestId
- [ ] #2 GET /calculations/{requestId} liefert Status und MQ-Ergebnis
- [ ] #3 GET /calculations/history?limit=10 liefert die letzten 10 DB-Ergebnisse
<!-- AC:END -->
