# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **433** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -0% | 130 · -5% | 196 · -5% | 290 · -9% | 335 · -5% | 48 · -1% |
| H6 | 79 · -14% | 140 · -11% | 234 · -2% | 337 · -5% | 381 · -5% | 52 · -1% |
| D | 87 · -8% | 151 · -9% | 240 · -2% | 327 · -4% | 390 · -4% | 43 · +6% |
| L | 97 · -20% | 166 · -11% | 228 · +2% | 324 · -1% | 373 · -2% | 57 · -16% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 61 · +17% | 80 · +6% | 15 · +15%* |
| D+fade | 50 · -20% | 73 · -12% | 102 · -3% | 120 · -4% | 121 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 90 · -11% | 134 · -8% | 202 · -4% | 292 · -8% | 336 · -3% | 47 · -23% |
| H6 | 109 · -5% | 168 · -8% | 244 · -6% | 339 · -6% | 387 · -7% | 46 · -20% |
| D | 105 · -0% | 168 · -4% | 239 · -4% | 341 · -6% | 395 · -6% | 38 · -5% |
| L | 95 · -10% | 158 · -3% | 240 · -10% | 309 · -6% | 365 · -7% | 65 · -15% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 44 · -1% | 66 · -5% | 96 · -9% | 122 · -13% | 130 · -15% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -23% | 127 · -18% | 199 · -14% | 281 · -6% | 328 · -8% | 54 · -11% |
| H6 | 90 · -18% | 153 · -6% | 227 · -8% | 331 · -7% | 383 · -6% | 50 · +4% |
| D | 89 · -12% | 161 · -9% | 236 · -8% | 336 · -7% | 388 · -7% | 45 · -6% |
| L | 107 · -14% | 167 · -11% | 235 · -4% | 331 · -5% | 378 · -5% | 51 · -9% |
| D+conf | 7 · +12%* | 27 · +26%* | 45 · +18% | 71 · +9% | 85 · +13% | 15 · -14%* |
| D+fade | 56 · -14% | 85 · -6% | 109 · -14% | 142 · -20% | 146 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 87 · -14% | 132 · -18% | 206 · -13% | 291 · -11% | 331 · -13% | 51 · -10% |
| H6 | 108 · -22% | 176 · -16% | 253 · -11% | 345 · -11% | 388 · -10% | 45 · -16% |
| D | 104 · -12% | 162 · -12% | 245 · -6% | 344 · -9% | 387 · -10% | 46 · +12% |
| L | 101 · -6% | 155 · -18% | 232 · -13% | 320 · -11% | 373 · -12% | 56 · +18% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 53 · -17% | 80 · -9% | 112 · -8% | 141 · -13% | 147 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 121 · -13% | 191 · -8% | 280 · -4% | 103 · -16% |
| H6 | 31 · -39% | 104 · -25% | 163 · -17% | 233 · -12% | 329 · -14% | 104 · -1% |
| D | 33 · -36% | 110 · -17% | 172 · -11% | 248 · -16% | 333 · -10% | 100 · -10% |
| L | 36 · -52% | 113 · -14% | 176 · -8% | 253 · -13% | 342 · -11% | 88 · -13% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 46 · +8% | 64 · +13% | 30 · +14% |
| D+fade | 23 · -42%* | 67 · -23% | 93 · -16% | 123 · -22% | 138 · -18% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.066 (n=196) | +0.034 (n=234) | +0.029 (n=240) | -0.004 (n=228) | -0.167 (n=42) | +0.039 (n=102) |
| spread · B | +0.005 (n=202) | +0.078 (n=244) | +0.025 (n=239) | +0.071 (n=240) | -0.289 (n=38) | +0.042 (n=96) |
| ml · A | -0.002 (n=199) | -0.002 (n=227) | -0.001 (n=236) | -0.000 (n=235) | -0.001 (n=45) | -0.003 (n=109) |
| ml · B | -0.006 (n=206) | -0.002 (n=253) | -0.002 (n=245) | -0.000 (n=232) | -0.006 (n=44) | -0.001 (n=112) |
| total · T | +0.876 (n=121) | +0.276 (n=163) | +0.093 (n=172) | +0.051 (n=176) | +0.069 (n=29) | +0.172 (n=93) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 383 | +0.049 (0.20) | – | – | – |
| spread · A · D | 433 | +0.118 (0.57) | – | – | – |
| spread · B · E | 383 | -0.046 (-0.20) | – | – | – |
| spread · B · D | 433 | -0.077 (-0.36) | – | – | – |
| ml · A · E | 382 | – | 0.2190 | 0.2097 | +0.0092 (2.52) |
| ml · A · D | 433 | – | 0.2198 | 0.2104 | +0.0094 (2.39) |
| ml · B · E | 382 | – | 0.2203 | 0.2097 | +0.0105 (2.48) |
| ml · B · D | 433 | – | 0.2207 | 0.2104 | +0.0103 (2.62) |
| total · T · E | 383 | +0.016 (0.06) | – | – | – |
| total · T · D | 433 | -0.378 (-1.57) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._