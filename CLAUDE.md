# CLAUDE.md — ourEventRings (OER)

> **Session protocol**: Read this file → Read OCR-docs `docs/OCR_VISION.md` (section 6.6 data flow, section 9 NCR) → Read `README.md` → Execute the task.

---

## What this repo is

ourEventRings turns scan traffic from ourSharedEvents into the **Node, Corridor and Ring** layers of the NCR approach (OCR_VISION section 9, OSE ADR-009, OCR ADR-010). Python, run by CI against committed practice data. It is the analytics and intelligence product (OER) in the OCR line.

Full description, commands and what each module computes: `README.md`. Code is the source of truth; when this file and the code disagree, the code wins.

---

## Product identity

| Field | Value |
|-------|-------|
| Code | OER |
| Full name | OurEventRings |
| Type | Intelligence and analytics (NCR layers, research tables) |
| Data model | Counts on containers (QR posters and corridor cells), never people |
| Input | Weekly OSE export shape; today committed practice rows (`fixtures/`), made-up with a fixed seed |
| Status | Practice-data build in CI; the weekly BigQuery run comes with OSE-2216 |

---

## The rule this code keeps

It counts traffic on containers, never people. The only input is scans on QR posters: where a poster hangs (an H3 res 7 corridor cell), where its event is (another res 7 cell), the event type and the week. No phone id, cookie, return rate or location of a person is read. A file that carries such a column is refused whole (`ncr/rows.py`, tested in `tests/test_rows.py`).

The public layer is shapes only, no numbers (owner decision 2026-11-23; `check_public` in `ncr/layers.py`, tested in `tests/test_privacy_guards.py`). The admin layer withholds counts under 5 and rounds the rest down to 5.

---

## Links to other products

Every link that carries data, code or rules between OCR products is listed in OCR-docs `ocr-docs-brain/data-edges.yaml`. **A data link that is not listed there is not allowed.**

- **This repo's data links today:** data comes in from OSE (E1, built, class A), ourWKRP (E2, `contract_only`), ourAirwaves (E3, `contract_only`) and OSM (E4, `contract_only`). Nothing in this repo calls another product's database. Products emit, OER ingests.
- **Shared links every spoke has:** C1 (the hub's design system, pinned in `.ocr-hub-ref`) and G1 (the brain's rules and checks).
- **Before writing code that sends or reads another product's data:** add the link to `data-edges.yaml` in an OCR-docs PR first, with its privacy class and what enforces it. The field-level rules stay in OCR-docs `docs/architecture/OCR_ARCHITECTURE_oerAggregationBoundary.md`.

Product id in that file: `oer`.

---

## How to check your work

- Tests: `python -m pytest -q tests`
- Practice rows must equal what the generator makes: `python -m ncr practice --out /tmp/practice`, then `diff -q fixtures/practice-rows.csv /tmp/practice/practice-rows.csv` (CI does this).
- Mutation floors in `mutation-floors.json` may never be lowered (`docs/mutation-testing.md`).
- CI: `NCR layers`, `Mutation testing`, `Design system check`.

---

## Environment: staging, not the owner's computer

A standing order from the owner (2026-11-14) for every session.

- **Staging is the environment of record.** Work is run and checked against staging (`stg.oursharedevents.com`, `stg.ourwkrp.com`). A result counts when it is seen on staging, or in the CI that deploys to it.
- **Never the owner's own computer.** Do not ask the owner to run, build, seed or check anything on their machine, and do not plan work that depends on it. A throwaway worker inside a CI job or a session's own container is a test rig: it can support a result, and it does not stand in for staging.
- **One exception: a private showcase instance.** Its data file and built pages stay private. They are never committed, loaded into staging or published until the owner says the people named in them have agreed.
- **This grants nothing else.** Staging changes only through CI after a merge to `main`. Who merges, who deploys and who holds credentials are unchanged, and production is not staging.

## Thread limits: budget, three tries, one owner per PR

A standing order from the owner (2026-11-27) for every session.

- **Budget.** At the start, write a rough budget on the checklist (for example 1 hour, or 3 CI runs). At twice the budget, stop and report what is done and what is left. Go on only when the owner says so.
- **Three tries, then stop.** After 3 failed tries at the same thing (the same failing test, check, command or fix), stop and report what was tried, the exact error, and the next idea. No fourth try without the owner's word.
- **One owner per PR.** Only the session that opened a PR pushes to it. Any other session sends its finding to that session or to the owner, and does not push. The owner can hand a PR to a new session in words.

---

## DAC compliance

| File | Purpose | Status |
|------|---------|--------|
| CLAUDE.md | Session protocol | Present |
| README.md | What the code does and how to run it | Present |
| SKILL.md | Reusable skills | Present |

Vision lives in OCR-docs `docs/OCR_VISION.md` only.

---

## CCR Protocol

All production-grade decisions follow the CCR (Critical, Conservative, Recursive) protocol. See `OCR-docs/skills/ccr-protocol.knowledge.md` for the full spec.

---

*Derived from OCR-docs/docs/OCR_VISION.md and this repo's README*
*Last updated: December 10 2026*
*Owner: Matt*
*Status: new 2026-12-10, awaiting human review.*
