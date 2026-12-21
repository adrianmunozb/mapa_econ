# Verificación contra fuente primaria

Generado con `python -m wem verify` el 2026-12-21. Compara lo que publica la app
con la institución que produce cada dato. Muestra: DEU, ESP, ITA, FRA, GRC, PRT, NLD, BGR.

## 1. Tipo oficial de la zona euro (BIS en la app) frente al BCE

Fuente primaria: [ECB Data Portal, facilidad de depósito (DFR)](https://data.ecb.europa.eu/data/datasets/FM/FM.B.U2.EUR.4F.KR.DFR.LEV).

| País | App | Periodo app | BCE (DFR) | Fecha BCE | Veredicto |
|---|---:|---|---:|---|---|
| DEU | 2.50 | 2026-12 | 2.75 | 2026-12-23 | DISTINTO |
| ESP | 2.50 | 2026-12 | 2.75 | 2026-12-23 | DISTINTO |
| BGR | 2.50 | 2026-12 | 2.75 | 2026-12-23 | DISTINTO |

## 2. Prima de riesgo frente al Bund (pb)

Fuente primaria: [Eurostat `irt_lt_mcby_m`](https://ec.europa.eu/eurostat/databrowser/view/irt_lt_mcby_m/default/table),
recalculada aquí con el mismo mes para el país y para Alemania. Se excluyen las series
con el mismo valor tres meses seguidos (no son precios de mercado).

| País | App (pb) | Mes app | Eurostat hoy (pb) | Mes Eurostat | Veredicto |
|---|---:|---|---:|---|---|
| DEU | 0.0 | 2026-11 | 0.0 | 2026-11 | OK |
| ESP | 59.5 | 2026-11 | 59.5 | 2026-11 | OK |
| ITA | 120.4 | 2026-11 | 120.4 | 2026-11 | OK |
| FRA | 151.7 | 2026-11 | 151.7 | 2026-11 | OK |
| GRC | 89.7 | 2026-11 | 89.7 | 2026-11 | OK |
| PRT | 44.6 | 2026-11 | 44.6 | 2026-11 | OK |
| NLD | 9.9 | 2026-11 | 9.9 | 2026-11 | OK |
| BGR | — | — | — | — | excluido: serie sin variación |

## 3. Capa de bonos (rentabilidad a 10 años) frente a Eurostat

La capa de bonos toma la fuente más reciente de cada país. Esta tabla mide si el valor
coincide con Eurostat para el mismo mes y cuántos meses va por detrás del último dato.
Por eso el diferencial se calcula aparte (sección 2) y no restando valores de esta capa.

| País | App 10A (%) | Fecha app | Fuente app | Eurostat mismo mes (%) | Dif. (pb) | Eurostat último (%) | Desfase (meses) | Veredicto |
|---|---:|---|---|---:|---:|---:|---:|---|
| DEU | 3.280 | 2026-12-21 | Deutsche Bundesbank | — | — | 3.293 (2026-11) | -1 | OK |
| ESP | 4.070 | 2026-10 | Banco de España · table 22.7 | 4.066 | 0.4 | 3.888 (2026-11) | 1 | OK |
| ITA | 4.497 | 2026-11 | Eurostat · EMU convergence criterion bond yields | 4.497 | 0.0 | 4.497 (2026-11) | 0 | OK |
| FRA | 4.766 | 2026-11-24 | Banque de France · CNO-TEC | 4.810 | -4.4 | 4.810 (2026-11) | 0 | OK |
| GRC | 4.190 | 2026-11 | Eurostat · EMU convergence criterion bond yields | 4.190 | 0.0 | 4.190 (2026-11) | 0 | OK |
| PRT | 3.739 | 2026-11 | Eurostat · EMU convergence criterion bond yields | 3.739 | 0.0 | 3.739 (2026-11) | 0 | OK |
| NLD | 3.392 | 2026-11 | Eurostat · EMU convergence criterion bond yields | 3.392 | 0.0 | 3.392 (2026-11) | 0 | OK |
| BGR | 4.090 | 2026-11 | Eurostat · EMU convergence criterion bond yields | 4.090 | 0.0 | 4.090 (2026-11) | 0 | OK |

## 4. Inflación (FMI en la app) frente al IPCA de Eurostat

Fuente primaria: [Eurostat `prc_hicp_minr`](https://ec.europa.eu/eurostat/databrowser/view/prc_hicp_minr/default/table)
(tasa anual, total). La app usa el IPC nacional del FMI y Eurostat el IPC armonizado: son
conceptos distintos, así que se tolera hasta 0.5 pp.

| País | App (%) | Mes app | IPCA mismo mes (%) | Dif. (pp) | Veredicto |
|---|---:|---|---:|---:|---|
| DEU | 2.61 | 2026-11 | 2.70 | -0.09 | OK |
| ESP | 4.87 | 2026-10 | 4.90 | -0.03 | OK |
| ITA | 5.51 | 2026-10 | 5.60 | -0.09 | OK |
| FRA | 3.40 | 2026-10 | 3.70 | -0.30 | OK |
| GRC | 5.74 | 2026-10 | 5.70 | 0.04 | OK |
| PRT | 3.04 | 2026-07 | 3.10 | -0.06 | OK |
| NLD | 3.71 | 2026-10 | 3.30 | 0.41 | OK |
| BGR | 5.86 | 2026-11 | 6.00 | -0.14 | OK |

**Filas que requieren atención: 3.**
