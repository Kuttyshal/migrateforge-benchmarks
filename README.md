# MigrateForge public benchmarks

Sanitized parity scorecards for MigrateForge’s published PHP → Java 21 / Spring Boot migration benchmarks.

**Canonical public record:** [https://migrateforge.com/proof/](https://migrateforge.com/proof/)

Measured on engine commit `f67bea2`, tag `adr066-replay-router`. InvoicePlane v1.7.2 source is pinned at `aaeea1e` (367 recorded fixtures). WA Blast Pro source is pinned at `985a566` (660 recorded fixtures). Every recorded fixture carries a parity row in both waves.

| Suite | Role | Result |
| --- | --- | --- |
| **4 waves** | WA Blast Pro waves 1–2 + InvoicePlane waves 1–2 | **2,054** compared fixture rows at **100.00%** on both the Java-route gate and the system gate, write-effect diffs **0** |
| **Q07 CI3 conformance** | CodeIgniter 3 adapter suite (not an app migration wave) | **83/83** fixtures, fixture / de-duplicated / route-weighted each 100. That is a result on this suite, not the cutover gate |

Both application suites are **benchmarks**, not client projects. WA Blast Pro is MigrateForge’s own production multi-tenant SaaS (source is **not** in this repo). InvoicePlane is open source: [InvoicePlane/InvoicePlane](https://github.com/InvoicePlane/InvoicePlane).

These are results, not the threshold. The gate blocks cutover until the lowest of the three parity numbers is at or above **95%** and write-effect differences are zero. 100.00% is better than the gate requires. A description of MigrateForge as blocking until journeys match 100% is wrong.

## Scorecards

Each cell is fixture / de-duplicated / route-weighted.

| Scorecard | Java-route | System |
| --- | --- | --- |
| [WA Blast Pro wave 1](scorecards/wa-blast-pro-wave-1.md) | 193/193 · 60/60 · 42/42 | 652/652 · 339/339 · 161/161 |
| [WA Blast Pro wave 2](scorecards/wa-blast-pro-wave-2.md) | 379/379 · 182/182 · 77/77 | 657/657 · 343/343 · 161/161 |
| [InvoicePlane wave 1](scorecards/invoiceplane-wave-1.md) | 133/133 · 30/30 · 13/13 | 360/360 · 213/213 · 165/165 |
| [InvoicePlane wave 2](scorecards/invoiceplane-wave-2.md) | 153/153 · 50/50 · 31/31 | 360/360 · 213/213 · 165/165 |
| [Q07 CI3 conformance](scorecards/ci3-conformance-q07.md) | 83/83 on this suite | — |
| [T02 seeded catch rate](scorecards/catch-rate-t02.md) | WABP1 **57.14%** (24/42); IP1 **35.89%** (14/39) | — |

## Two gates, three rates

Each wave is measured twice.

**Java-route parity** asks whether the migrated code is right: of the requests the Java application answered, how many reproduce the recording exactly?

**System parity** asks whether the cutover is safe: of every request in the recording — dispatched the way a strangler cutover dispatches it, migrated routes to Java and everything else to the legacy PHP application, both sharing one database and one session store — how many reproduce the recording?

Each gate reports three rates: fixture, de-duplicated, and route-weighted.

100.00% on both gates, on all four waves. Zero write-effect differences, zero differences in outgoing API calls, zero differences in mail.

Requests we cannot compare are counted, not dropped. Three to four per wave are marked skipped with the reason stated. Journeys a wave does not replay carry explicit out-of-wave rows, so no fixture is ever absent from a count.

A re-run from a clean export of `f67bea2` reproduced all 2,054 fixture rows identically.

## Correction — 27 November 2026

We previously published "858 fixtures at 100% parity across four waves." That figure counted only the requests routed to the Java application — 133, 153, 193 and 379 — and left the rest of the recorded traffic out of the denominator entirely. Requests to routes not yet migrated were being sent to Java, answered with a 404, and dropped from the count rather than compared.

The figures above replace the earlier ones. They cover 2,054 compared fixture rows rather than 858, at the same 100.00%, on two gates rather than one.

## Free size/risk reports (not parity)

These measure application size and risk for pricing. They are **not** parity results and contain **no** source code. USD list amounts use **1 USD = 92.80 INR** (as of 23 November 2026).

- [wa-blast-pro free report (PDF)](https://migrateforge.com/samples/wa-blast-pro.pdf) (26,436 PHP LOC)
- [InvoicePlane free report (PDF)](https://migrateforge.com/samples/invoiceplane.pdf)
- [WA Blast Pro sample Assessment (PDF)](https://migrateforge.com/samples/wa-blast-pro-assessment.pdf) (26,436 PHP LOC — same LOC as the free report)

**PHP version: not determined.** `composer.json` declares no `require.php` constraint, and no `php -i` output was supplied for this application. Attach a `php -i` dump from the production host and this report will state the running version and its end-of-life date. Until then, end-of-life status is unconfirmed — we don't infer a production runtime from a Dockerfile or a local image tag, because a wrong version would make the security timeline wrong in our favour.

## What this repo does **not** contain

- PHP or generated Java source for WA Blast Pro
- Database dumps, traffic captures, or fixture payloads
- Customer code or secrets

## Product

[MigrateForge](https://migrateforge.com/) migrates PHP applications to Java Spring Boot. Cutover stays blocked until the lowest of the three parity numbers is at or above 95% and write-effect differences are zero.

- Proof: https://migrateforge.com/proof/
- How it works: https://migrateforge.com/how-it-works/
- Contact: https://migrateforge.com/contact/
