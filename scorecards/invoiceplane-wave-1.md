# InvoicePlane — wave 1

Canonical public record: [https://migrateforge.com/proof/](https://migrateforge.com/proof/)

## Application

| Field | Value |
| --- | --- |
| Benchmark | [InvoicePlane](https://github.com/InvoicePlane/InvoicePlane) v1.7.2 (public OSS) |
| Source pin | `aaeea1e` |
| Recorded fixtures | 367, every one carrying a parity row in both waves |
| Engine | `f67bea2`, tag `adr066-replay-router` |
| Stack measured in free report | CodeIgniter 3.4.0 |
| Wave | 1 of the published set |
| Source in this repo | **None** — use upstream InvoicePlane |

## Java-route parity (result)

| Measure | Result |
| --- | ---: |
| Fixture | **133/133** |
| De-duplicated | **30/30** |
| Route-weighted | **13/13** |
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
| Auth / CSRF sweeps | Ran |
| Tests | 139 |

100.00% is the measured result. The gate is 95% on the lowest of the three rates and zero write-effect differences.

## Free report (size / risk / price — not parity)

https://migrateforge.com/samples/invoiceplane.pdf
