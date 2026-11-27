# InvoicePlane — wave 2

Canonical public record: [https://migrateforge.com/proof/](https://migrateforge.com/proof/)

## Application

| Field | Value |
| --- | --- |
| Benchmark | [InvoicePlane](https://github.com/InvoicePlane/InvoicePlane) v1.7.2 (public OSS) |
| Source pin | `aaeea1e` |
| Recorded fixtures | 367, every one carrying a parity row in both waves |
| Engine | `f67bea2`, tag `adr066-replay-router` |
| Stack measured in free report | CodeIgniter 3.4.0 |
| Wave | 2 of the published set |
| Scope (published) | 49 units, 1,667 lines of PHP across six CRUD modules |
| Source in this repo | **None** — use upstream InvoicePlane |

## Java-route parity (result)

| Measure | Result |
| --- | ---: |
| Fixture | **153/153** |
| De-duplicated | **50/50** |
| Route-weighted | **31/31** |
| Rate | **100.00%** |

## System parity (result)

| Measure | Result |
| --- | ---: |
| Fixture | **360/360** |
| De-duplicated | **213/213** |
| Route-weighted | **165/165** |
| Rate | **100.00%** |
| Write-effect differences | **0** |
| Outgoing API-call differences | **0** |
| Mail differences | **0** |
| HIGH quality findings | **0** |
| Tests | 216 |

100.00% is the measured result. The gate is 95% on the lowest of the three rates and zero write-effect differences.

## Honest middle (before hand fixes)

| Milestone | Distinct-journey match |
| --- | ---: |
| First full three-way comparison after the generated app would start | **82%** |
| After hand fixes | **100%** result on this wave, not the cutover gate |
| Hand-fix rate | **9.7** per 1,000 PHP lines |

Most fixes landed in the CodeIgniter adapter layer (redirect, validation messages, model pagination / form values), so the next CI3 application starts with them already solved.

## Free report (size / risk / price — not parity)

https://migrateforge.com/samples/invoiceplane.pdf
