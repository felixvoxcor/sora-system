# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **434** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 66 · -2% | 131 · -6% | 197 · -5% | 291 · -9% | 336 · -6% | 48 · -1% |
| H6 | 80 · -15% | 141 · -11% | 235 · -3% | 338 · -5% | 382 · -5% | 52 · -1% |
| D | 88 · -9% | 152 · -10% | 241 · -3% | 328 · -5% | 391 · -4% | 43 · +6% |
| L | 98 · -20% | 167 · -11% | 229 · +1% | 325 · -1% | 374 · -2% | 57 · -16% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 61 · +17% | 80 · +6% | 15 · +15%* |
| D+fade | 50 · -20% | 73 · -12% | 102 · -3% | 120 · -4% | 121 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 90 · -11% | 134 · -8% | 202 · -4% | 292 · -8% | 337 · -3% | 47 · -23% |
| H6 | 109 · -5% | 168 · -8% | 244 · -6% | 339 · -6% | 387 · -7% | 47 · -22% |
| D | 105 · -0% | 168 · -4% | 239 · -4% | 341 · -6% | 396 · -6% | 38 · -5% |
| L | 95 · -10% | 158 · -3% | 240 · -10% | 309 · -6% | 366 · -7% | 65 · -15% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 44 · -1% | 66 · -5% | 96 · -9% | 122 · -13% | 130 · -15% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -23% | 128 · -19% | 200 · -15% | 282 · -6% | 329 · -9% | 54 · -11% |
| H6 | 91 · -19% | 154 · -7% | 228 · -8% | 332 · -8% | 384 · -6% | 50 · +4% |
| D | 90 · -13% | 162 · -10% | 237 · -8% | 337 · -7% | 389 · -7% | 45 · -6% |
| L | 108 · -15% | 168 · -11% | 236 · -5% | 332 · -5% | 379 · -5% | 51 · -9% |
| D+conf | 7 · +12%* | 27 · +26%* | 45 · +18% | 71 · +9% | 85 · +13% | 15 · -14%* |
| D+fade | 57 · -16% | 86 · -7% | 110 · -15% | 143 · -20% | 147 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 87 · -14% | 132 · -18% | 206 · -13% | 292 · -11% | 332 · -12% | 51 · -10% |
| H6 | 108 · -22% | 176 · -16% | 253 · -11% | 345 · -11% | 389 · -10% | 45 · -16% |
| D | 104 · -12% | 162 · -12% | 245 · -6% | 344 · -9% | 388 · -10% | 46 · +12% |
| L | 101 · -6% | 155 · -18% | 232 · -13% | 320 · -11% | 374 · -12% | 56 · +18% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 76 · -1% | 17 · -1%* |
| D+fade | 53 · -17% | 80 · -9% | 112 · -8% | 141 · -13% | 147 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 122 · -14% | 192 · -9% | 281 · -4% | 103 · -16% |
| H6 | 31 · -39% | 105 · -26% | 164 · -17% | 234 · -12% | 330 · -14% | 104 · -1% |
| D | 33 · -36% | 111 · -17% | 173 · -12% | 249 · -16% | 334 · -10% | 100 · -10% |
| L | 36 · -52% | 113 · -14% | 177 · -8% | 254 · -14% | 343 · -11% | 88 · -13% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 46 · +8% | 64 · +13% | 30 · +14% |
| D+fade | 23 · -42%* | 68 · -24% | 94 · -17% | 124 · -23% | 139 · -19% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.061 (n=197) | +0.034 (n=235) | +0.025 (n=241) | -0.009 (n=229) | -0.167 (n=42) | +0.039 (n=102) |
| spread · B | +0.005 (n=202) | +0.078 (n=244) | +0.025 (n=239) | +0.071 (n=240) | -0.289 (n=38) | +0.042 (n=96) |
| ml · A | -0.002 (n=200) | -0.002 (n=228) | -0.001 (n=237) | -0.000 (n=236) | -0.001 (n=45) | -0.003 (n=110) |
| ml · B | -0.006 (n=206) | -0.002 (n=253) | -0.002 (n=245) | -0.000 (n=232) | -0.006 (n=44) | -0.001 (n=112) |
| total · T | +0.869 (n=122) | +0.280 (n=164) | +0.098 (n=173) | +0.051 (n=177) | +0.069 (n=29) | +0.181 (n=94) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 384 | +0.041 (0.16) | – | – | – |
| spread · A · D | 434 | +0.112 (0.54) | – | – | – |
| spread · B · E | 384 | -0.043 (-0.19) | – | – | – |
| spread · B · D | 434 | -0.075 (-0.35) | – | – | – |
| ml · A · E | 383 | – | 0.2193 | 0.2098 | +0.0095 (2.58) |
| ml · A · D | 434 | – | 0.2201 | 0.2104 | +0.0097 (2.46) |
| ml · B · E | 383 | – | 0.2202 | 0.2098 | +0.0104 (2.45) |
| ml · B · D | 434 | – | 0.2206 | 0.2104 | +0.0103 (2.61) |
| total · T · E | 384 | +0.009 (0.03) | – | – | – |
| total · T · D | 434 | -0.382 (-1.59) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._