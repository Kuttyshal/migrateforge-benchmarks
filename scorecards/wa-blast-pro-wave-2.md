# WA Blast Pro — wave 2

Canonical public record: [https://migrateforge.com/proof/](https://migrateforge.com/proof/)

## Application

| Field | Value |
| --- | --- |
| Benchmark | wa-blast-pro (MigrateForge production multi-tenant SaaS) |
| Source pin | `985a566` |
| Recorded fixtures | 660, every one carrying a parity row in both waves |
| Engine | `f67bea2`, tag `adr066-replay-router` |
| Stack measured in free report | Plain PHP |
| Wave | 2 of the published set |
| Source in this repo | **None** (sanitized scorecard only) |

## Java-route parity (result)

| Measure | Result |
| --- | ---: |
| Fixture | **379/379** |
| De-duplicated | **182/182** |
| Route-weighted | **77/77** |
| Rate | **100.00%** |

## System parity (result)

| Measure | Result |
| --- | ---: |
| Fixture | **657/657** |
| De-duplicated | **343/343** |
| Route-weighted | **161/161** |
| Rate | **100.00%** |
| Write-effect differences | **0** |
| Outgoing API-call differences | **0** |
| Mail differences | **0** |
| HIGH quality findings | **0** |

100.00% is the measured result. The gate is 95% on the lowest of the three rates and zero write-effect differences.

## Size (this wave)

| Metric | Value |
| --- | ---: |
| PHP lines (non-blank, non-comment) | 6,500 |
| Java lines generated | 16,728 |
| Tests generated | 549 |

## Free report (size / risk / price — not parity)

https://migrateforge.com/samples/wa-blast-pro.pdf
