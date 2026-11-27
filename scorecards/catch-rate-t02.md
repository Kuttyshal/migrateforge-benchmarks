# T02 — Seeded mutation catch rate

Canonical public record: [https://migrateforge.com/proof/](https://migrateforge.com/proof/)

**Deterministic plant sites. Earlier, higher figures used randomised sites and are withdrawn.**

Seed key (engine image `86222b7`): `1:86222b7f2fc5386b2d18fdd3e41da06b54b6e89b`

Excluded rate = caught / (caught + missed) after dropping EQUIVALENT and operator NOT_APPLICABLE.

## Waves (record)

| Wave | Excluded rate | Caught / considered | Raw |
| --- | ---: | ---: | ---: |
| WA Blast Pro wave 1 | **57.14%** | 24/42 | 53.33% (24/45) |
| InvoicePlane wave 1 | **35.89%** | 14/39 | 33.33% (14/42) |

NOT_REACHED and COVERAGE_GAP sites are counted as misses rather than excluded, so these rates understate what the checker does on routes the capture actually covers.

WA Blast Pro wave 2 has no seeded catch-rate record. Its parity result is separate: Java-route 379/379 · 182/182 · 77/77 and system 657/657 · 343/343 · 161/161, both 100.00%, which is a result and not the 95% gate.

## Five critical categories (seeded)

| Category | WA Blast Pro wave 1 | InvoicePlane wave 1 |
| --- | --- | --- |
| Lost writes (`SKIP_SIDE_EFFECT`) | 100% (3/3) | 100% (1/1) |
| Outgoing calls (`OUTBOUND_PAYLOAD`) | 100% (2/2) | not exercised (0 sites reached) |
| Escaping (`MISSING_ESCAPE`) | 2/3 | 2/3 |
| HTTP status | 100% (3/3) | 2/3 |
| Access control (AUTH / CSRF / TENANT) | AUTH 0/3, CSRF 2/2, TENANT not exercised (0 sites reached) | AUTH 2/3, CSRF 0/3, TENANT not exercised (0 sites reached) |

Seeded detection of access-control faults is the weakest category. It is not the only control: the authentication and CSRF sweeps run as separate gates on every verify, independently of mutation testing.

Source methodology: MigrateForge internal T02 harness notes; numbers match the published proof page.
