# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **404** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -2% | 121 · -4% | 185 · -4% | 274 · -9% | 315 · -6% | 43 · -2% |
| H6 | 71 · -15% | 130 · -10% | 221 · -3% | 315 · -5% | 352 · -4% | 52 · -1% |
| D | 81 · -8% | 140 · -9% | 225 · -2% | 305 · -4% | 363 · -4% | 41 · +2% |
| L | 91 · -21% | 154 · -10% | 214 · +2% | 304 · -0% | 349 · -2% | 52 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 46 · -22% | 66 · -14% | 92 · -7% | 109 · -8% | 110 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 81 · -8% | 123 · -4% | 187 · -1% | 273 · -6% | 314 · -2% | 44 · -26% |
| H6 | 101 · -1% | 154 · -4% | 226 · -4% | 315 · -5% | 360 · -6% | 44 · -17% |
| D | 96 · +3% | 154 · -2% | 221 · -3% | 318 · -5% | 370 · -6% | 34 · -11% |
| L | 89 · -8% | 147 · -2% | 223 · -9% | 287 · -5% | 341 · -6% | 60 · -21% |
| D+conf | 11 · +5%* | 25 · -16%* | 34 · -10% | 57 · -6% | 68 · -4% | 6 · +27%* |
| D+fade | 40 · -0% | 59 · -7% | 89 · -11% | 114 · -15% | 121 · -17% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · -20% | 121 · -16% | 187 · -13% | 268 · -6% | 310 · -9% | 47 · -2% |
| H6 | 81 · -16% | 142 · -3% | 213 · -7% | 311 · -6% | 356 · -5% | 48 · +8% |
| D | 81 · -5% | 148 · -7% | 221 · -6% | 314 · -5% | 363 · -5% | 41 · -12% |
| L | 98 · -8% | 154 · -8% | 219 · -1% | 310 · -3% | 355 · -2% | 45 · -2% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 81 · +16% | 12 · -35%* |
| D+fade | 53 · -13% | 77 · -7% | 100 · -15% | 130 · -21% | 134 · -21% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 81 · -8% | 122 · -12% | 192 · -8% | 272 · -8% | 310 · -10% | 47 · -7% |
| H6 | 99 · -15% | 163 · -11% | 235 · -7% | 321 · -7% | 360 · -7% | 44 · -17% |
| D | 95 · -5% | 150 · -7% | 227 · -3% | 321 · -6% | 361 · -9% | 43 · +19% |
| L | 95 · -2% | 142 · -14% | 216 · -10% | 299 · -8% | 348 · -11% | 52 · +16% |
| D+conf | 14 · +2%* | 22 · -10%* | 40 · -21% | 64 · -4% | 69 · +1% | 17 · -1%* |
| D+fade | 50 · -12% | 75 · -5% | 105 · -6% | 132 · -11% | 138 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 113 · -12% | 180 · -6% | 264 · -2% | 94 · -19% |
| H6 | 27 · -37%* | 96 · -23% | 153 · -15% | 215 · -9% | 308 · -13% | 96 · +2% |
| D | 30 · -36% | 104 · -14% | 162 · -9% | 231 · -15% | 312 · -9% | 92 · -13% |
| L | 33 · -53% | 106 · -12% | 164 · -7% | 235 · -12% | 319 · -10% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 42 · +14% | 59 · +20% | 29 · +18%* |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 116 · -21% | 130 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.097 (n=185) | +0.032 (n=221) | +0.018 (n=225) | +0.000 (n=214) | -0.167 (n=42) | +0.022 (n=92) |
| spread · B | +0.048 (n=187) | +0.115 (n=226) | +0.032 (n=221) | +0.085 (n=223) | -0.353 (n=34) | +0.045 (n=89) |
| ml · A | -0.002 (n=187) | -0.002 (n=213) | -0.001 (n=221) | +0.000 (n=219) | -0.002 (n=44) | -0.003 (n=100) |
| ml · B | -0.005 (n=192) | -0.000 (n=235) | -0.001 (n=227) | +0.000 (n=216) | -0.004 (n=40) | -0.001 (n=105) |
| total · T | +0.920 (n=113) | +0.222 (n=153) | +0.093 (n=162) | +0.030 (n=164) | +0.038 (n=26) | +0.180 (n=89) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 358 | +0.054 (0.21) | – | – | – |
| spread · A · D | 404 | +0.112 (0.51) | – | – | – |
| spread · B · E | 358 | +0.004 (0.02) | – | – | – |
| spread · B · D | 404 | -0.024 (-0.11) | – | – | – |
| ml · A · E | 357 | – | 0.2227 | 0.2136 | +0.0091 (2.38) |
| ml · A · D | 404 | – | 0.2238 | 0.2149 | +0.0089 (2.16) |
| ml · B · E | 357 | – | 0.2223 | 0.2136 | +0.0087 (1.95) |
| ml · B · D | 404 | – | 0.2239 | 0.2149 | +0.0091 (2.20) |
| total · T · E | 358 | +0.097 (0.33) | – | – | – |
| total · T · D | 404 | -0.357 (-1.43) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._