# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **441** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · +1% | 135 · -4% | 201 · -4% | 296 · -9% | 342 · -6% | 48 · -1% |
| H6 | 81 · -13% | 144 · -9% | 240 · -2% | 344 · -5% | 388 · -5% | 53 · -3% |
| D | 89 · -8% | 154 · -9% | 246 · -2% | 334 · -5% | 397 · -4% | 44 · +4% |
| L | 99 · -19% | 169 · -10% | 235 · +1% | 331 · -2% | 381 · -2% | 57 · -16% |
| D+conf | 10 · +15%* | 22 · +22%* | 46 · +30% | 65 · +18% | 84 · +8% | 15 · +15%* |
| D+fade | 50 · -20% | 73 · -12% | 103 · -4% | 121 · -4% | 122 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 91 · -12% | 135 · -8% | 204 · -4% | 298 · -8% | 343 · -3% | 47 · -23% |
| H6 | 111 · -5% | 170 · -8% | 248 · -6% | 345 · -6% | 394 · -6% | 47 · -22% |
| D | 108 · +1% | 171 · -3% | 243 · -4% | 346 · -6% | 403 · -6% | 38 · -5% |
| L | 97 · -10% | 161 · -2% | 244 · -10% | 313 · -6% | 371 · -7% | 67 · -15% |
| D+conf | 14 · -4%* | 28 · -18%* | 39 · -12% | 64 · -7% | 77 · -6% | 6 · +27%* |
| D+fade | 45 · -3% | 67 · -7% | 98 · -11% | 124 · -14% | 132 · -17% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 71 · -22% | 131 · -19% | 205 · -15% | 287 · -6% | 335 · -9% | 54 · -11% |
| H6 | 93 · -19% | 158 · -8% | 233 · -8% | 339 · -8% | 391 · -7% | 50 · +4% |
| D | 92 · -13% | 165 · -10% | 241 · -9% | 343 · -8% | 395 · -7% | 46 · -6% |
| L | 110 · -15% | 172 · -13% | 240 · -6% | 338 · -6% | 385 · -6% | 52 · -8% |
| D+conf | 7 · +12%* | 27 · +26%* | 45 · +18% | 72 · +10% | 86 · +14% | 15 · -14%* |
| D+fade | 57 · -16% | 86 · -7% | 111 · -16% | 145 · -21% | 149 · -21% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 88 · -15% | 133 · -18% | 208 · -14% | 297 · -12% | 337 · -13% | 52 · -8% |
| H6 | 111 · -24% | 179 · -17% | 256 · -12% | 351 · -11% | 396 · -10% | 45 · -16% |
| D | 107 · -12% | 165 · -11% | 249 · -7% | 350 · -9% | 395 · -11% | 46 · +12% |
| L | 103 · -6% | 157 · -18% | 235 · -13% | 326 · -12% | 380 · -13% | 57 · +19% |
| D+conf | 17 · -5%* | 25 · -13%* | 45 · -21% | 69 · -6% | 78 · +1% | 17 · -1%* |
| D+fade | 54 · -18% | 81 · -10% | 113 · -9% | 142 · -14% | 148 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 124 · -14% | 194 · -9% | 284 · -4% | 106 · -15% |
| H6 | 31 · -39% | 105 · -26% | 165 · -18% | 236 · -13% | 333 · -14% | 108 · -1% |
| D | 33 · -36% | 112 · -18% | 175 · -12% | 253 · -17% | 340 · -10% | 101 · -9% |
| L | 36 · -52% | 114 · -15% | 178 · -9% | 258 · -14% | 349 · -11% | 89 · -12% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 47 · +6% | 65 · +12% | 31 · +17% |
| D+fade | 23 · -42%* | 69 · -25% | 95 · -18% | 125 · -24% | 140 · -20% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.080 (n=201) | +0.033 (n=240) | +0.020 (n=246) | -0.013 (n=235) | -0.174 (n=46) | +0.039 (n=103) |
| spread · B | +0.000 (n=204) | +0.069 (n=248) | +0.021 (n=243) | +0.070 (n=244) | -0.282 (n=39) | +0.041 (n=98) |
| ml · A | -0.002 (n=205) | -0.002 (n=233) | -0.001 (n=241) | -0.000 (n=240) | -0.001 (n=45) | -0.003 (n=111) |
| ml · B | -0.006 (n=208) | -0.002 (n=256) | -0.002 (n=249) | -0.000 (n=235) | -0.006 (n=45) | -0.001 (n=113) |
| total · T | +0.879 (n=124) | +0.261 (n=165) | +0.097 (n=175) | +0.039 (n=178) | +0.069 (n=29) | +0.158 (n=95) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 390 | +0.052 (0.21) | – | – | – |
| spread · A · D | 441 | +0.097 (0.47) | – | – | – |
| spread · B · E | 390 | -0.076 (-0.34) | – | – | – |
| spread · B · D | 441 | -0.076 (-0.36) | – | – | – |
| ml · A · E | 389 | – | 0.2180 | 0.2087 | +0.0093 (2.56) |
| ml · A · D | 441 | – | 0.2185 | 0.2089 | +0.0096 (2.46) |
| ml · B · E | 389 | – | 0.2194 | 0.2087 | +0.0107 (2.54) |
| ml · B · D | 441 | – | 0.2190 | 0.2089 | +0.0101 (2.60) |
| total · T · E | 390 | +0.013 (0.05) | – | – | – |
| total · T · D | 441 | -0.386 (-1.63) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._