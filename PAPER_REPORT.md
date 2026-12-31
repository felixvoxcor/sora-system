# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **428** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -0% | 130 · -5% | 196 · -5% | 289 · -9% | 334 · -6% | 48 · -1% |
| H6 | 77 · -14% | 137 · -10% | 231 · -2% | 334 · -5% | 376 · -4% | 52 · -1% |
| D | 86 · -7% | 149 · -8% | 238 · -1% | 325 · -4% | 386 · -4% | 42 · +4% |
| L | 96 · -19% | 164 · -10% | 226 · +3% | 321 · -0% | 370 · -1% | 55 · -17% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 61 · +17% | 80 · +6% | 14 · +10%* |
| D+fade | 50 · -20% | 73 · -12% | 102 · -3% | 120 · -4% | 121 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 90 · -11% | 133 · -7% | 201 · -3% | 291 · -8% | 335 · -3% | 47 · -23% |
| H6 | 108 · -4% | 165 · -7% | 241 · -6% | 334 · -6% | 382 · -6% | 46 · -20% |
| D | 104 · +1% | 166 · -4% | 236 · -4% | 337 · -6% | 390 · -6% | 38 · -5% |
| L | 94 · -9% | 157 · -2% | 238 · -9% | 305 · -5% | 361 · -7% | 64 · -17% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 44 · -1% | 66 · -5% | 96 · -9% | 122 · -13% | 129 · -15% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -23% | 127 · -18% | 198 · -15% | 280 · -7% | 327 · -9% | 54 · -11% |
| H6 | 87 · -20% | 150 · -7% | 224 · -8% | 327 · -7% | 378 · -6% | 50 · +4% |
| D | 87 · -10% | 159 · -8% | 234 · -7% | 333 · -6% | 385 · -6% | 43 · -11% |
| L | 105 · -12% | 165 · -10% | 232 · -3% | 328 · -4% | 375 · -4% | 49 · -10% |
| D+conf | 7 · +12%* | 27 · +26%* | 45 · +18% | 71 · +9% | 85 · +13% | 14 · -26%* |
| D+fade | 56 · -14% | 85 · -6% | 109 · -14% | 142 · -20% | 146 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 87 · -14% | 132 · -18% | 205 · -12% | 290 · -11% | 330 · -12% | 51 · -10% |
| H6 | 106 · -21% | 173 · -16% | 250 · -11% | 340 · -10% | 383 · -9% | 45 · -16% |
| D | 103 · -11% | 160 · -11% | 241 · -5% | 339 · -8% | 382 · -10% | 46 · +12% |
| L | 100 · -5% | 153 · -17% | 230 · -12% | 316 · -10% | 369 · -12% | 55 · +16% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 53 · -17% | 80 · -9% | 112 · -8% | 140 · -12% | 146 · -16% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 120 · -13% | 190 · -8% | 279 · -4% | 103 · -16% |
| H6 | 31 · -39% | 104 · -25% | 162 · -16% | 229 · -11% | 325 · -13% | 103 · -2% |
| D | 33 · -36% | 109 · -16% | 170 · -10% | 244 · -15% | 329 · -9% | 99 · -11% |
| L | 36 · -52% | 112 · -13% | 174 · -8% | 250 · -13% | 338 · -10% | 87 · -14% |
| D+conf | 3 · +28%* | 12 · +27%* | 28 · +9%* | 45 · +10% | 63 · +15% | 30 · +14% |
| D+fade | 23 · -42%* | 67 · -23% | 93 · -16% | 123 · -22% | 138 · -18% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.066 (n=196) | +0.017 (n=231) | +0.025 (n=238) | -0.009 (n=226) | -0.167 (n=42) | +0.039 (n=102) |
| spread · B | +0.010 (n=201) | +0.079 (n=241) | +0.025 (n=236) | +0.071 (n=238) | -0.289 (n=38) | +0.042 (n=96) |
| ml · A | -0.003 (n=198) | -0.003 (n=224) | -0.001 (n=234) | -0.000 (n=232) | -0.001 (n=45) | -0.003 (n=109) |
| ml · B | -0.005 (n=205) | -0.002 (n=250) | -0.002 (n=241) | -0.000 (n=230) | -0.006 (n=44) | -0.001 (n=112) |
| total · T | +0.867 (n=120) | +0.265 (n=162) | +0.082 (n=170) | +0.040 (n=174) | +0.036 (n=28) | +0.172 (n=93) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 382 | +0.047 (0.19) | – | – | – |
| spread · A · D | 428 | +0.129 (0.62) | – | – | – |
| spread · B · E | 382 | -0.037 (-0.17) | – | – | – |
| spread · B · D | 428 | -0.049 (-0.23) | – | – | – |
| ml · A · E | 381 | – | 0.2185 | 0.2090 | +0.0095 (2.60) |
| ml · A · D | 428 | – | 0.2200 | 0.2109 | +0.0091 (2.29) |
| ml · B · E | 381 | – | 0.2193 | 0.2090 | +0.0104 (2.44) |
| ml · B · D | 428 | – | 0.2207 | 0.2109 | +0.0098 (2.47) |
| total · T · E | 382 | +0.024 (0.08) | – | – | – |
| total · T · D | 428 | -0.357 (-1.47) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._