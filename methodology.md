# Methodology

Canonical narrative and numbers: [https://migrateforge.com/proof/](https://migrateforge.com/proof/)

Engine commit `f67bea2`, tag `adr066-replay-router`. InvoicePlane source `aaeea1e`. WA Blast Pro source `985a566`.

## Recorded journeys

MigrateForge records real user journeys from the legacy PHP application (responses, database changes, and outbound messages). A path invented in a workshop is not a recorded journey.

During parity, every request in the recording is dispatched the way a strangler cutover dispatches it: migrated routes to Java, everything else to the legacy PHP application, both sharing one database and one session store.

## Two gates

| Gate | Question |
| --- | --- |
| Java-route | Of the requests the Java application answered, how many reproduce the recording exactly? |
| System | Of every request in the recording, dispatched as a cutover would dispatch it, how many reproduce the recording? |

## The three rates

Each gate reports three rates. They are results when a wave is published. They are not the threshold.

| Measure | Meaning |
| --- | --- |
| Fixture | Share of compared fixtures whose HTTP response, write-effects, and outgoing calls matched |
| De-duplicated | Share of distinct behaviours after near-identical journeys are collapsed |
| Route-weighted | Match rate weighted so a handful of noisy endpoints cannot dominate |

The gate blocks cutover until the **lowest** of those three numbers is at or above **95%** and write-effect differences are **0**. The published waves measured 100.00% on both gates. That is better than the gate requires.

Requests that cannot be compared are counted, not dropped. Three to four per wave are marked skipped with the reason stated — layout-library URLs the migrated app returns 404 for, and requests the PHP application itself answered with a 500 during recording. Journeys a wave does not replay carry explicit out-of-wave rows.

## Write-effect gate

Parity also compares database mutations, outgoing API calls, and mail. **Write-effect differences must be 0** before a wave can pass the gate, even when the three rates are above 95%.

## Auth / CSRF and quality

Published waves ran auth and CSRF sweeps. Gate quality on the published close: **0 critical**, **0 HIGH** findings.

## Application waves vs Q07

| Suite | What it proves |
| --- | --- |
| WA Blast Pro waves 1–2 | Plain PHP multi-tenant SaaS, source `985a566`, 660 recorded fixtures |
| InvoicePlane waves 1–2 | CodeIgniter 3 public OSS benchmark, source `aaeea1e`, 367 recorded fixtures |
| Q07 CI3 conformance | Java adapter behaves like CodeIgniter 3 APIs (83 fixtures) |

Q07 is **not** one of the four application waves. Do not add its 83 fixtures into the 2,054 compared-fixture-row total.

## Sanitization

This repository publishes **scorecards only**. It does not redistribute:

- application source (except pointing at public InvoicePlane upstream)
- captures, HAR files, or fixture bodies
- internal run IDs, LLM spend, or local paths

## Honest middle (InvoicePlane wave 2)

The finished 100% result on its own does not show effort, and it is not the cutover gate. On InvoicePlane wave 2 — 49 units, 1,667 lines of PHP across six CRUD modules (the migrated wave 2, not wave 2 of the indicative free-report plan) — the first full three-way comparison after the generated application would start matched **82%** of distinct journeys. Hand fixes took the result to **100%** at **9.7** fixes per 1,000 lines of PHP — mostly adapter-layer fixes that benefit the next CodeIgniter application. The gate remains 95% on the lowest of the three rates and zero write-effect differences.

## Correction — 27 November 2026

An earlier publication counted only Java-routed requests (133, 153, 193, and 379) and called the sum 858 fixtures at 100% parity. Requests to routes not yet migrated were sent to Java, answered with a 404, and dropped from the count. Those coverage denominators (193/194, 379/380, 134/138, 153/153) belonged to that method. They are withdrawn. The scorecards in this repo replace them.
