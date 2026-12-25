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
- GSD-Subagenten projektlokal installiert: `.opencode/agents` (65 Agent-Definitionen, `agents_installed: true`, `missing_agents: 0`).
- Skills installiert: gh-cli, podman, project-manager-backlog, 9 Superpowers-Process-Skills, 7 Java/Spring-Skills (awesome-copilot).
- `.opencode/gsd-core/` ist in `.gitignore` (Installer-Laufzeit, reproduzierbar via `npx @opengsd/gsd-core@latest --opencode`).

## Next Action
`/gsd-discuss-phase 1` oder direkt Start mit Backlog-Task `TASK-2.1.1` (M0-Basis) nach Planning-Gate-Freigabe.
