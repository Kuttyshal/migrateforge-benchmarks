# Methodology

The published measurement for InvoicePlane wave 1 and WA Blast Pro waves 1 and 2 is [certificates/2026-12-10.md](certificates/2026-12-10.md). The product narrative is [https://migrateforge.com/proof/](https://migrateforge.com/proof/).

**Withdrawn, 6 December 2026.** Do not cite 2,054 compared fixture rows, 100.00% parity, 367 fixtures as a completed result, the scorecard figures 193/193, 379/379, 133/133, and 153/153, or the catch rates 57.14% and 35.89% as current. The 27 November 2026 note that replaced an earlier 858-fixture figure with 2,054 rows is withdrawn with them. The 10 December certificates re-measure three waves; quote those rates only from that file, with their denominators. 133/133 and 153/153 are not re-issued.

Engine commit `f67bea2`, tag `adr066-replay-router`, is a historical pin. The numbers previously published from it are not current.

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

The gate blocks cutover until the **lowest** of those three numbers is at or above **95%** and write-effect differences are **0**.

Requests that cannot be compared are counted, not dropped. Three to four per wave are marked skipped with the reason stated: layout-library URLs the migrated app returns 404 for, and requests the PHP application itself answered with a 500 during recording. Journeys a wave does not replay carry explicit out-of-wave rows.

## Write-effect gate

Parity also compares database mutations, outgoing API calls, and mail. **Write-effect differences must be 0** before a wave can pass the gate, even when the three rates are above 95%.

## Auth / CSRF and quality

Auth and CSRF sweeps on the withdrawn publication are not a current result. See the proof page.

## Application waves vs Q07

| Suite | What it proves |
| --- | --- |
| WA Blast Pro waves 1–2 | Plain PHP multi-tenant SaaS, source `985a566`, 660 recorded fixtures |
| InvoicePlane waves 1–2 | CodeIgniter 3 public OSS benchmark, source `aaeea1e`. In progress. See the proof page. |
| Q07 CI3 conformance | Not a current result. Withdrawn with the scorecards on 6 December 2026. |

## Sanitization

This repository publishes scorecards and parity certificates. It does not redistribute:

- application source (except pointing at public InvoicePlane upstream)
- captures, HAR files, or fixture files
- LLM spend or local paths

A certificate names the plan, snapshot, run, and Java commit it is bound to, and may quote the differing bytes of an open item.

## Withdrawal, 6 December 2026

The scorecards in this repository do not replace the earlier publication with a new current result. Both the earlier 858-fixture figure and the later tables are withdrawn. The 10 December 2026 certificates are a separate measurement and do not revive those scorecards.
