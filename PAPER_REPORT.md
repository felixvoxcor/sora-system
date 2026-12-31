# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **427** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -0% | 130 · -5% | 195 · -5% | 288 · -9% | 333 · -6% | 48 · -1% |
| H6 | 77 · -14% | 137 · -10% | 230 · -2% | 333 · -5% | 375 · -5% | 52 · -1% |
| D | 86 · -7% | 148 · -9% | 237 · -2% | 324 · -4% | 385 · -4% | 42 · +4% |
| L | 96 · -19% | 163 · -10% | 225 · +2% | 320 · -1% | 369 · -1% | 55 · -17% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 61 · +17% | 80 · +6% | 14 · +10%* |
| D+fade | 50 · -20% | 72 · -13% | 101 · -4% | 119 · -4% | 120 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 90 · -11% | 133 · -7% | 201 · -3% | 291 · -8% | 335 · -3% | 46 · -25% |
| H6 | 108 · -4% | 165 · -7% | 241 · -6% | 334 · -6% | 381 · -6% | 46 · -20% |
| D | 104 · +1% | 166 · -4% | 236 · -4% | 337 · -6% | 390 · -6% | 37 · -8% |
| L | 94 · -9% | 157 · -2% | 238 · -9% | 305 · -5% | 360 · -6% | 64 · -17% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 44 · -1% | 66 · -5% | 96 · -9% | 122 · -13% | 129 · -15% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -23% | 127 · -18% | 197 · -15% | 279 · -6% | 326 · -9% | 54 · -11% |
| H6 | 87 · -20% | 149 · -6% | 223 · -7% | 326 · -7% | 377 · -6% | 50 · +4% |
| D | 87 · -10% | 158 · -7% | 233 · -7% | 332 · -6% | 384 · -6% | 43 · -11% |
| L | 105 · -12% | 164 · -9% | 231 · -3% | 327 · -4% | 374 · -4% | 49 · -10% |
| D+conf | 7 · +12%* | 27 · +26%* | 45 · +18% | 71 · +9% | 85 · +13% | 14 · -26%* |
| D+fade | 56 · -14% | 84 · -5% | 108 · -13% | 141 · -19% | 145 · -19% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 87 · -14% | 132 · -18% | 205 · -12% | 290 · -11% | 330 · -12% | 50 · -8% |
| H6 | 106 · -21% | 173 · -16% | 250 · -11% | 340 · -10% | 383 · -9% | 44 · -17% |
| D | 103 · -11% | 160 · -11% | 241 · -5% | 339 · -8% | 382 · -10% | 45 · +14% |
| L | 100 · -5% | 153 · -17% | 230 · -12% | 316 · -10% | 368 · -12% | 55 · +16% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 53 · -17% | 80 · -9% | 112 · -8% | 140 · -12% | 146 · -16% | 4 · +36%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 80 · -19% | 119 · -13% | 189 · -8% | 278 · -4% | 103 · -16% |
| H6 | 31 · -39% | 103 · -24% | 161 · -16% | 228 · -10% | 324 · -13% | 103 · -2% |
| D | 33 · -36% | 109 · -16% | 169 · -10% | 243 · -15% | 328 · -9% | 99 · -11% |
| L | 36 · -52% | 112 · -13% | 173 · -7% | 249 · -13% | 337 · -10% | 87 · -14% |
| D+conf | 3 · +28%* | 12 · +27%* | 27 · +13%* | 44 · +13% | 62 · +17% | 30 · +14% |
| D+fade | 23 · -42%* | 67 · -23% | 93 · -16% | 123 · -22% | 138 · -18% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.072 (n=195) | +0.022 (n=230) | +0.025 (n=237) | -0.009 (n=225) | -0.167 (n=42) | +0.040 (n=101) |
| spread · B | +0.010 (n=201) | +0.079 (n=241) | +0.025 (n=236) | +0.071 (n=238) | -0.289 (n=38) | +0.042 (n=96) |
| ml · A | -0.002 (n=197) | -0.003 (n=223) | -0.001 (n=233) | -0.000 (n=231) | -0.001 (n=45) | -0.003 (n=108) |
| ml · B | -0.005 (n=205) | -0.002 (n=250) | -0.002 (n=241) | -0.000 (n=230) | -0.006 (n=44) | -0.001 (n=112) |
| total · T | +0.857 (n=119) | +0.261 (n=161) | +0.083 (n=169) | +0.040 (n=173) | +0.037 (n=27) | +0.172 (n=93) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 381 | +0.047 (0.19) | – | – | – |
| spread · A · D | 427 | +0.128 (0.61) | – | – | – |
| spread · B · E | 381 | -0.037 (-0.17) | – | – | – |
| spread · B · D | 427 | -0.049 (-0.23) | – | – | – |
| ml · A · E | 380 | – | 0.2185 | 0.2091 | +0.0094 (2.55) |
| ml · A · D | 427 | – | 0.2201 | 0.2111 | +0.0089 (2.24) |
| ml · B · E | 380 | – | 0.2195 | 0.2091 | +0.0104 (2.43) |
| ml · B · D | 427 | – | 0.2209 | 0.2111 | +0.0098 (2.47) |
| total · T · E | 381 | +0.025 (0.09) | – | – | – |
| total · T · D | 427 | -0.356 (-1.47) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._