# Project State — Verteilter Taschenrechner (Java)

## Current Position
Phase: 1 — Skeleton & Walking Skeleton (M0 vorbereitet, M1 geplant)
Status: Planung abgeschlossen; Implementierung noch nicht begonnen.

## Decisions
- Integer-Arithmetik; Division = Java-Integer-Division (truncation toward zero)
- Kein Operand darf 0 sein (gilt für beide Operanden bei allen Operatoren)
- Async: `202 Accepted` + `requestId`, SOAP asynchron, MQ-Konsum + DB-Lesen im Frontend, Polling in WebUI
- Backlog.md CLI als PM-System; GSD-Planungsartefakte ergänzend
- M8 (Auth & Security) explizit gestrichen
- `origin/main` nur per PR (öffentliches GH-Repo `mc-chaos/gsd-verteiltertaschenrechner-java`)

## Blockers / Notes
- GSD-Subagent-Definitionen sind nicht global installiert (`npx @opengsd/gsd-core@latest --global` installiert sie); Planung erfolgt inline.
- Skills installiert: gh-cli, podman, project-manager-backlog, 9 Superpowers-Process-Skills, 7 Java/Spring-Skills (awesome-copilot).

## Next Action
`/gsd-discuss-phase 1` oder direkt Start mit Backlog-Task `TASK-2.1.1` (M0-Basis) nach Planning-Gate-Freigabe.
