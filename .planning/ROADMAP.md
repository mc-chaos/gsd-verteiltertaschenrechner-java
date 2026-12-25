# Roadmap — Verteilter Taschenrechner (Java)

Die Phasen spiegeln die Backlog.md-Meilensteine aus `docs/templates/meilensteine.md`. Jede Arbeit hängt an genau einem Meilenstein; Details liegen in der `backlog` CLI.

## Phase 1: Skeleton & Walking Skeleton
**Goal:** Lauffähiger End-to-End-Durchstich einer Berechnung durch alle Komponenten (M0 + M1).
**Success Criteria**:
1. `scripts/doctor.sh` ist grün (M0-Exit-Kriterium).
2. `podman-compose` startet nginx, Frontend, Backend, PostgreSQL und ActiveMQ.
3. Eine gültige Berechnung (`7 / 2 = 3`) erscheint unter der Berechnung und in der Historie.
4. Erster Robot-Framework/Playwright-E2E-Test ist grün.

**Requirements:** FLOW-01..09, OPS-01..02

## Phase 2: Domain-Kern & Services
**Goal:** Fachliche Regeln, Schnittstellenverträge und Persistenz sauber getrennt und abgesichert (M2 + M3).
**Success Criteria**:
1. Validierung „Ganzzahl, keine 0, 4 Operatoren“ ist in Frontend und Backend unit-getestet.
2. SOAP- und REST-Verträge sind dokumentiert und kontraktgetestet.
3. Integer-Division inkl. negativer Operanden ist verifiziert.

**Requirements:** INPUT-01..04, FLOW-02..07

## Phase 3: Infrastruktur, Observability & Acceptance/E2E
**Goal:** Betriebssicherheit, Logs/Metriken/Traces und vollständige E2E-Abnahme-Matrix (M4 + M5).
**Success Criteria**:
1. Für jeden ADR/PDR existiert mindestens ein E2E-Test.
2. Jeder UI-Button ist positiv, negativ und funktionsübergreifend getestet.
3. Historie zeigt genau die letzten 10 Ergebnisse in absteigender Reihenfolge.

**Requirements:** QUAL-01..03, FLOW-08..09

## Phase 4: Dokumentation & CI/Release
**Goal:** Vollständige, aktuelle und vernetzte Dokumentation sowie automatisierte PR-Pipeline (M6 + M7).
**Success Criteria**:
1. `README.md`, `docs/PROJECT.md`, `docs/SPECS.md`, `docs/architecture.md`, `docs/testing.md`, ADR/PDR und `docs/decisions/index.md` sind vollständig und aktuell.
2. CI führt Build, Unit-/Integrationstests und E2E-Suite aus; Branch Protection `main` erfordert PR.
3. SemVer-Versionierung und Release-Artefakte sind eingerichtet.

**Requirements:** QUAL-04..05, OPS-02

## Phase 5: Human Acceptance
**Goal:** Abnahme durch den Menschen und Abschluss (M9).
**Success Criteria**:
1. Menschliche Abnahme des lauffähigen Systems und der Dokumentation ist dokumentiert.
2. M8 (Auth & Security) ist ausdrücklich als gestrichen vermerkt.

**Requirements:** alle v1 Requirements

---

**Meilensteine (Backlog.md):** M0, M1, M2, M3, M4, M5, M6, M7, M9 · M8 gestrichen · Mx nur bei Direktive.
