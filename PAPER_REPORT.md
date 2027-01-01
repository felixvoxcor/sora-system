# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **437** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · +1% | 133 · -4% | 199 · -4% | 294 · -9% | 339 · -5% | 48 · -1% |
| H6 | 81 · -13% | 143 · -10% | 237 · -2% | 341 · -5% | 385 · -5% | 52 · -1% |
| D | 89 · -8% | 154 · -9% | 243 · -2% | 331 · -4% | 394 · -4% | 43 · +6% |
| L | 99 · -19% | 169 · -10% | 232 · +2% | 328 · -1% | 377 · -2% | 57 · -16% |
| D+conf | 10 · +15%* | 22 · +22%* | 44 · +32% | 63 · +19% | 82 · +8% | 15 · +15%* |
| D+fade | 50 · -20% | 73 · -12% | 102 · -3% | 120 · -4% | 121 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 90 · -11% | 134 · -8% | 203 · -3% | 295 · -8% | 340 · -2% | 47 · -23% |
| H6 | 109 · -5% | 168 · -8% | 246 · -6% | 342 · -6% | 390 · -6% | 47 · -22% |
| D | 105 · -0% | 168 · -4% | 240 · -5% | 343 · -6% | 399 · -6% | 38 · -5% |
| L | 95 · -10% | 158 · -3% | 241 · -10% | 310 · -6% | 367 · -7% | 67 · -15% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 75 · -6% | 6 · +27%* |
| D+fade | 44 · -1% | 66 · -5% | 97 · -10% | 123 · -14% | 131 · -16% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 71 · -22% | 130 · -19% | 202 · -15% | 284 · -6% | 332 · -9% | 54 · -11% |
| H6 | 93 · -19% | 156 · -7% | 230 · -8% | 335 · -8% | 387 · -7% | 50 · +4% |
| D | 92 · -13% | 164 · -10% | 239 · -8% | 340 · -8% | 392 · -7% | 45 · -6% |
| L | 110 · -15% | 170 · -11% | 238 · -5% | 335 · -6% | 382 · -5% | 51 · -9% |
| D+conf | 7 · +12%* | 27 · +26%* | 45 · +18% | 71 · +9% | 85 · +13% | 15 · -14%* |
| D+fade | 57 · -16% | 86 · -7% | 110 · -15% | 144 · -21% | 148 · -21% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 87 · -14% | 132 · -18% | 207 · -13% | 295 · -11% | 335 · -13% | 51 · -10% |
| H6 | 109 · -23% | 177 · -17% | 254 · -12% | 348 · -11% | 392 · -10% | 45 · -16% |
| D | 104 · -12% | 162 · -12% | 246 · -7% | 346 · -9% | 391 · -10% | 46 · +12% |
| L | 101 · -6% | 155 · -18% | 232 · -13% | 322 · -11% | 376 · -13% | 57 · +19% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 77 · -1% | 17 · -1%* |
| D+fade | 53 · -17% | 80 · -9% | 112 · -8% | 141 · -13% | 147 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 123 · -15% | 193 · -9% | 282 · -5% | 105 · -16% |
| H6 | 31 · -39% | 105 · -26% | 165 · -18% | 236 · -13% | 332 · -14% | 105 · -2% |
| D | 33 · -36% | 112 · -18% | 174 · -12% | 251 · -17% | 337 · -10% | 100 · -10% |
| L | 36 · -52% | 114 · -15% | 178 · -9% | 256 · -14% | 346 · -11% | 88 · -13% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 47 · +6% | 65 · +12% | 30 · +14% |
| D+fade | 23 · -42%* | 69 · -25% | 95 · -18% | 125 · -24% | 140 · -20% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.070 (n=199) | +0.030 (n=237) | +0.021 (n=243) | -0.013 (n=232) | -0.182 (n=44) | +0.039 (n=102) |
| spread · B | +0.010 (n=203) | +0.073 (n=246) | +0.025 (n=240) | +0.071 (n=241) | -0.289 (n=38) | +0.041 (n=97) |
| ml · A | -0.002 (n=202) | -0.002 (n=230) | -0.001 (n=239) | -0.000 (n=238) | -0.001 (n=45) | -0.003 (n=110) |
| ml · B | -0.006 (n=207) | -0.002 (n=254) | -0.002 (n=246) | -0.000 (n=232) | -0.006 (n=44) | -0.001 (n=112) |
| total · T | +0.870 (n=123) | +0.261 (n=165) | +0.086 (n=174) | +0.039 (n=178) | +0.069 (n=29) | +0.158 (n=95) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 387 | +0.058 (0.24) | – | – | – |
| spread · A · D | 437 | +0.118 (0.57) | – | – | – |
| spread · B · E | 387 | -0.030 (-0.14) | – | – | – |
| spread · B · D | 437 | -0.068 (-0.32) | – | – | – |
| ml · A · E | 386 | – | 0.2185 | 0.2092 | +0.0093 (2.55) |
| ml · A · D | 437 | – | 0.2194 | 0.2098 | +0.0096 (2.43) |
| ml · B · E | 386 | – | 0.2196 | 0.2092 | +0.0104 (2.47) |
| ml · B · D | 437 | – | 0.2201 | 0.2098 | +0.0103 (2.64) |
| total · T · E | 387 | -0.000 (-0.00) | – | – | – |
| total · T · D | 437 | -0.388 (-1.62) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._