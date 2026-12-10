# MigrateForge public benchmarks

Sanitized notes for MigrateForge’s published PHP to Java 21 / Spring Boot migration benchmarks.

**Published measurement, 10 December 2026:** [certificates/2026-12-10.md](certificates/2026-12-10.md). The product narrative is [https://migrateforge.com/proof/](https://migrateforge.com/proof/).

## Certificates, 10 December 2026

Three parity certificates: InvoicePlane wave 1, WA Blast Pro wave 1, and WA Blast Pro wave 2. Each covers one wave. The content hash is the SHA-256 of the canonical JSON with that id left blank. Cite a rate only with the denominator and the open items in that file.

193/193 and 379/379 appear there as Java-route gates. They are not the withdrawn scorecard figures. InvoicePlane wave 1 is schema 4, content `sha256:68499a15a9f2bbd34c41f4c395bfd96901ecc1218b58bcc89c9f8b3ec6d12557`: 61 of 61 fixtures, including the wrong-password login, handler lines 26 of 33, scope 1 of 245 routes and 154 of 901 units. WA Blast Pro wave 1 is schema 4, content `sha256:73705455961c9fa78392f9a4f65ed3e9095dd795d37ad9fbca98ca71d16b9809`: 193 of 193 fixtures, strict HTML 193 of 193, handler lines 514 of 1,105, scope 47 of 138 routes and 143 of 591 units. The schema 1 ids previously published in this file, `sha256:99f2620315f552b011979eb1b6cd975996e9971718dc24d8b13cae2d6f4a9f7e` and `sha256:0ec7c2e1fbc665326faef6509f6a7055e19b044af6c5be7adfabff79e422813d`, are superseded. WA Blast Pro wave 2 has no schema 4 certificate. Its schema 1 record remains `sha256:fb4205246a0dbcbb350ccaeee43a8d64490bb5206ae5bbe134aaf72b94fcab00`.

## Withdrawn, 6 December 2026

The scorecards in this repository are not current results. Withdrawn on 6 December 2026:

- 2,054 compared fixture rows at 100.00%
- 367 recorded fixtures as a completed parity result
- per-wave figures 193/193, 379/379, 133/133, and 153/153
- catch rates 57.14% and 35.89%
- the 27 November 2026 correction that presented 2,054 rows as the replacement for an earlier 858-fixture figure

Do not cite any of those scorecard figures as the current record. 133/133, 153/153, the 2,054-row total, the 858-fixture total, and the catch rates are not re-issued. The 10 December certificates are the published measurement for the three waves they name.

Both application suites are benchmarks, not client projects. WA Blast Pro is MigrateForge’s own production multi-tenant SaaS (source is not in this repo). InvoicePlane is open source: [InvoicePlane/InvoicePlane](https://github.com/InvoicePlane/InvoicePlane).

## Scorecards

Each file below states the 6 December withdrawal. None of them is a current result. InvoicePlane wave 1 and WA Blast Pro waves 1 and 2 point at the 10 December certificate.

- [WA Blast Pro wave 1](scorecards/wa-blast-pro-wave-1.md)
- [WA Blast Pro wave 2](scorecards/wa-blast-pro-wave-2.md)
- [InvoicePlane wave 1](scorecards/invoiceplane-wave-1.md)
- [InvoicePlane wave 2](scorecards/invoiceplane-wave-2.md)
- [Q07 CI3 conformance](scorecards/ci3-conformance-q07.md)
- [T02 seeded catch rate](scorecards/catch-rate-t02.md)

## Free size/risk reports (not parity)

These measure application size and risk for pricing. They are not parity results and contain no source code. USD list amounts use 1 USD = 92.80 INR (as of 23 November 2026).

- [wa-blast-pro free report (PDF)](https://migrateforge.com/samples/wa-blast-pro.pdf) (26,436 PHP LOC)
- [InvoicePlane free report (PDF)](https://migrateforge.com/samples/invoiceplane.pdf)
- [WA Blast Pro sample Assessment (PDF)](https://migrateforge.com/samples/wa-blast-pro-assessment.pdf) (26,436 PHP LOC, same LOC as the free report)

**PHP version: not determined.** `composer.json` declares no `require.php` constraint, and no `php -i` output was supplied for this application. Attach a `php -i` dump from the production host and this report will state the running version and its end-of-life date. Until then, end-of-life status is unconfirmed. We do not infer a production runtime from a Dockerfile or a local image tag, because a wrong version would make the security timeline wrong in our favour.

## What this repo does not contain

- PHP or generated Java source for WA Blast Pro
- Database dumps, traffic captures, or fixture payloads
- Customer code or secrets

## Product

[MigrateForge](https://migrateforge.com/) migrates PHP applications to Java Spring Boot. Cutover stays blocked until the lowest of the three parity numbers is at or above 95% and write-effect differences are zero.

- Proof: https://migrateforge.com/proof/
- How it works: https://migrateforge.com/how-it-works/
- Contact: https://migrateforge.com/contact/
