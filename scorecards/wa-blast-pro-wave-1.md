# WA Blast Pro — wave 1

Canonical public record: [https://migrateforge.com/proof/](https://migrateforge.com/proof/)

## Application

| Field | Value |
| --- | --- |
| Benchmark | wa-blast-pro (MigrateForge production multi-tenant SaaS) |
| Source pin | `985a566` |
| Recorded fixtures | 660, every one carrying a parity row in both waves |
| Engine | `f67bea2`, tag `adr066-replay-router` |
| Stack measured in free report | Plain PHP |
| Wave | 1 of the published set |
| Source in this repo | **None** (sanitized scorecard only) |

## Java-route parity (result)

Of the requests the Java application answered, how many reproduce the recording exactly?

| Measure | Result |
| --- | ---: |
| Fixture | **193/193** |
| De-duplicated | **60/60** |
| Route-weighted | **42/42** |
| Rate | **100.00%** |

## System parity (result)

Of every request in the recording, dispatched as a strangler cutover would dispatch it.

| Measure | Result |
| --- | ---: |
| Fixture | **652/652** |
| De-duplicated | **339/339** |
| Route-weighted | **161/161** |
| Rate | **100.00%** |
| Write-effect differences | **0** |
| Outgoing API-call differences | **0** |
| Mail differences | **0** |
| HIGH quality findings | **0** |

100.00% is the measured result. The gate is 95% on the lowest of the three rates and zero write-effect differences.

Requests that cannot be compared are counted, not dropped. Three to four per wave are marked skipped with the reason stated.

## Size (this wave)

| Metric | Value |
| --- | ---: |
| PHP lines (non-blank, non-comment) | 3,591 |
| Java lines generated | 8,503 |
| Tests generated | 627 |

## Free report (size / risk / price — not parity)

https://migrateforge.com/samples/wa-blast-pro.pdf
