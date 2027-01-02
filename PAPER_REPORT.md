# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **442** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -1% | 136 · -5% | 202 · -5% | 297 · -9% | 343 · -6% | 48 · -1% |
| H6 | 82 · -12% | 145 · -8% | 241 · -2% | 345 · -5% | 389 · -5% | 53 · -3% |
| D | 90 · -9% | 155 · -9% | 247 · -3% | 335 · -5% | 398 · -5% | 44 · +4% |
| L | 100 · -20% | 170 · -10% | 236 · +1% | 332 · -2% | 382 · -2% | 57 · -16% |
| D+conf | 10 · +15%* | 22 · +22%* | 46 · +30% | 65 · +18% | 84 · +8% | 15 · +15%* |
| D+fade | 50 · -20% | 73 · -12% | 103 · -4% | 121 · -4% | 122 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 91 · -12% | 135 · -8% | 204 · -4% | 299 · -8% | 344 · -3% | 47 · -23% |
| H6 | 111 · -5% | 171 · -7% | 249 · -6% | 346 · -6% | 395 · -6% | 47 · -22% |
| D | 108 · +1% | 171 · -3% | 243 · -4% | 347 · -6% | 404 · -6% | 38 · -5% |
| L | 97 · -10% | 162 · -3% | 245 · -10% | 314 · -6% | 372 · -7% | 67 · -15% |
| D+conf | 14 · -4%* | 28 · -18%* | 39 · -12% | 64 · -7% | 77 · -6% | 6 · +27%* |
| D+fade | 45 · -3% | 67 · -7% | 98 · -11% | 124 · -14% | 132 · -17% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 72 · -23% | 132 · -20% | 206 · -15% | 288 · -7% | 336 · -9% | 54 · -11% |
| H6 | 94 · -20% | 159 · -9% | 234 · -9% | 340 · -9% | 392 · -7% | 50 · +4% |
| D | 93 · -14% | 166 · -11% | 242 · -10% | 344 · -8% | 396 · -8% | 46 · -6% |
| L | 111 · -16% | 173 · -13% | 241 · -6% | 339 · -6% | 386 · -6% | 52 · -8% |
| D+conf | 8 · -2%* | 28 · +21%* | 46 · +16% | 73 · +8% | 87 · +13% | 15 · -14%* |
| D+fade | 57 · -16% | 86 · -7% | 111 · -16% | 145 · -21% | 149 · -21% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 88 · -15% | 134 · -19% | 209 · -14% | 298 · -12% | 338 · -13% | 52 · -8% |
| H6 | 112 · -24% | 180 · -18% | 257 · -12% | 352 · -12% | 397 · -10% | 45 · -16% |
| D | 107 · -12% | 165 · -11% | 250 · -7% | 351 · -10% | 396 · -11% | 46 · +12% |
| L | 103 · -6% | 158 · -19% | 236 · -13% | 327 · -12% | 381 · -13% | 57 · +19% |
| D+conf | 17 · -5%* | 25 · -13%* | 46 · -23% | 70 · -7% | 79 · -1% | 17 · -1%* |
| D+fade | 54 · -18% | 81 · -10% | 113 · -9% | 142 · -14% | 148 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 124 · -14% | 195 · -9% | 285 · -4% | 106 · -15% |
| H6 | 31 · -39% | 105 · -26% | 165 · -18% | 237 · -12% | 334 · -14% | 108 · -1% |
| D | 33 · -36% | 112 · -18% | 175 · -12% | 254 · -17% | 341 · -10% | 101 · -9% |
| L | 36 · -52% | 114 · -15% | 178 · -9% | 259 · -14% | 350 · -11% | 89 · -12% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 47 · +6% | 65 · +12% | 31 · +17% |
| D+fade | 23 · -42%* | 69 · -25% | 95 · -18% | 125 · -24% | 140 · -20% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.079 (n=202) | +0.041 (n=241) | +0.020 (n=247) | -0.013 (n=236) | -0.174 (n=46) | +0.039 (n=103) |
| spread · B | +0.000 (n=204) | +0.076 (n=249) | +0.021 (n=243) | +0.069 (n=245) | -0.282 (n=39) | +0.041 (n=98) |
| ml · A | -0.002 (n=206) | -0.002 (n=234) | -0.001 (n=242) | -0.000 (n=241) | -0.001 (n=46) | -0.003 (n=111) |
| ml · B | -0.005 (n=209) | -0.002 (n=257) | -0.002 (n=250) | -0.000 (n=236) | -0.005 (n=46) | -0.001 (n=113) |
| total · T | +0.879 (n=124) | +0.261 (n=165) | +0.097 (n=175) | +0.039 (n=178) | +0.069 (n=29) | +0.158 (n=95) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 391 | +0.051 (0.21) | – | – | – |
| spread · A · D | 442 | +0.096 (0.47) | – | – | – |
| spread · B · E | 391 | -0.076 (-0.34) | – | – | – |
| spread · B · D | 442 | -0.076 (-0.36) | – | – | – |
| ml · A · E | 390 | – | 0.2178 | 0.2083 | +0.0095 (2.62) |
| ml · A · D | 442 | – | 0.2183 | 0.2085 | +0.0098 (2.51) |
| ml · B · E | 390 | – | 0.2190 | 0.2083 | +0.0107 (2.56) |
| ml · B · D | 442 | – | 0.2187 | 0.2085 | +0.0101 (2.61) |
| total · T · E | 391 | +0.008 (0.03) | – | – | – |
| total · T · D | 442 | -0.376 (-1.59) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._