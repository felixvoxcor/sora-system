# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **429** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -0% | 130 · -5% | 196 · -5% | 290 · -9% | 335 · -5% | 48 · -1% |
| H6 | 78 · -13% | 138 · -9% | 232 · -2% | 335 · -5% | 377 · -4% | 52 · -1% |
| D | 86 · -7% | 149 · -8% | 238 · -1% | 325 · -4% | 386 · -4% | 43 · +6% |
| L | 96 · -19% | 164 · -10% | 226 · +3% | 321 · -0% | 370 · -1% | 56 · -15% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 61 · +17% | 80 · +6% | 15 · +15%* |
| D+fade | 50 · -20% | 73 · -12% | 102 · -3% | 120 · -4% | 121 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 90 · -11% | 134 · -8% | 202 · -4% | 292 · -8% | 336 · -3% | 47 · -23% |
| H6 | 108 · -4% | 165 · -7% | 241 · -6% | 335 · -6% | 383 · -6% | 46 · -20% |
| D | 104 · +1% | 166 · -4% | 236 · -4% | 337 · -6% | 391 · -6% | 38 · -5% |
| L | 94 · -9% | 157 · -2% | 238 · -9% | 305 · -5% | 361 · -7% | 65 · -15% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 44 · -1% | 66 · -5% | 96 · -9% | 122 · -13% | 130 · -15% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -23% | 127 · -18% | 199 · -14% | 281 · -6% | 328 · -8% | 54 · -11% |
| H6 | 88 · -17% | 151 · -5% | 225 · -7% | 328 · -6% | 379 · -6% | 50 · +4% |
| D | 87 · -10% | 159 · -8% | 234 · -7% | 333 · -6% | 385 · -6% | 44 · -7% |
| L | 105 · -12% | 165 · -10% | 232 · -3% | 328 · -4% | 375 · -4% | 50 · -7% |
| D+conf | 7 · +12%* | 27 · +26%* | 45 · +18% | 71 · +9% | 85 · +13% | 15 · -14%* |
| D+fade | 56 · -14% | 85 · -6% | 109 · -14% | 142 · -20% | 146 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 87 · -14% | 132 · -18% | 206 · -13% | 291 · -11% | 331 · -13% | 51 · -10% |
| H6 | 106 · -21% | 173 · -16% | 250 · -11% | 341 · -10% | 384 · -9% | 45 · -16% |
| D | 103 · -11% | 160 · -11% | 241 · -5% | 340 · -8% | 383 · -10% | 46 · +12% |
| L | 100 · -5% | 153 · -17% | 230 · -12% | 316 · -10% | 369 · -12% | 56 · +18% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 53 · -17% | 80 · -9% | 112 · -8% | 141 · -13% | 147 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 121 · -13% | 191 · -8% | 280 · -4% | 103 · -16% |
| H6 | 31 · -39% | 104 · -25% | 162 · -16% | 230 · -11% | 326 · -13% | 103 · -2% |
| D | 33 · -36% | 110 · -17% | 171 · -11% | 245 · -16% | 330 · -10% | 99 · -11% |
| L | 36 · -52% | 113 · -14% | 175 · -9% | 251 · -13% | 339 · -10% | 87 · -14% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 46 · +8% | 64 · +13% | 30 · +14% |
| D+fade | 23 · -42%* | 67 · -23% | 93 · -16% | 123 · -22% | 138 · -18% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.066 (n=196) | +0.030 (n=232) | +0.025 (n=238) | -0.009 (n=226) | -0.167 (n=42) | +0.039 (n=102) |
| spread · B | +0.005 (n=202) | +0.079 (n=241) | +0.025 (n=236) | +0.071 (n=238) | -0.289 (n=38) | +0.042 (n=96) |
| ml · A | -0.002 (n=199) | -0.003 (n=225) | -0.001 (n=234) | -0.000 (n=232) | -0.001 (n=45) | -0.003 (n=109) |
| ml · B | -0.006 (n=206) | -0.002 (n=250) | -0.002 (n=241) | -0.000 (n=230) | -0.006 (n=44) | -0.001 (n=112) |
| total · T | +0.876 (n=121) | +0.265 (n=162) | +0.088 (n=171) | +0.051 (n=175) | +0.069 (n=29) | +0.172 (n=93) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 383 | +0.049 (0.20) | – | – | – |
| spread · A · D | 429 | +0.128 (0.61) | – | – | – |
| spread · B · E | 383 | -0.046 (-0.20) | – | – | – |
| spread · B · D | 429 | -0.052 (-0.24) | – | – | – |
| ml · A · E | 382 | – | 0.2190 | 0.2097 | +0.0092 (2.52) |
| ml · A · D | 429 | – | 0.2204 | 0.2113 | +0.0091 (2.28) |
| ml · B · E | 382 | – | 0.2203 | 0.2097 | +0.0105 (2.48) |
| ml · B · D | 429 | – | 0.2212 | 0.2113 | +0.0098 (2.49) |
| total · T · E | 383 | +0.016 (0.06) | – | – | – |
| total · T · D | 429 | -0.362 (-1.50) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._