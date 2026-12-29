# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **413** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -0% | 124 · -3% | 188 · -4% | 277 · -8% | 321 · -6% | 46 · +4% |
| H6 | 74 · -13% | 133 · -9% | 225 · -2% | 322 · -4% | 361 · -4% | 52 · -1% |
| D | 84 · -7% | 144 · -7% | 230 · -1% | 312 · -3% | 371 · -3% | 42 · +4% |
| L | 94 · -19% | 158 · -8% | 219 · +3% | 311 · +1% | 357 · -1% | 53 · -17% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 48 · -21% | 69 · -12% | 96 · -5% | 114 · -5% | 115 · -6% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -11% | 127 · -5% | 192 · -2% | 279 · -6% | 323 · -1% | 44 · -26% |
| H6 | 103 · -1% | 158 · -4% | 231 · -4% | 322 · -5% | 368 · -5% | 45 · -18% |
| D | 99 · +2% | 158 · -2% | 226 · -3% | 326 · -5% | 378 · -6% | 35 · -8% |
| L | 92 · -9% | 150 · -3% | 228 · -9% | 294 · -5% | 349 · -6% | 61 · -19% |
| D+conf | 12 · -3%* | 26 · -19%* | 36 · -10% | 60 · -7% | 71 · -6% | 6 · +27%* |
| D+fade | 42 · -0% | 62 · -5% | 92 · -9% | 118 · -13% | 125 · -15% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 67 · -23% | 124 · -18% | 190 · -15% | 271 · -7% | 316 · -9% | 50 · -8% |
| H6 | 84 · -19% | 145 · -5% | 218 · -8% | 318 · -7% | 365 · -6% | 48 · +8% |
| D | 84 · -9% | 153 · -8% | 227 · -7% | 321 · -6% | 372 · -5% | 41 · -12% |
| L | 101 · -11% | 158 · -9% | 225 · -2% | 317 · -3% | 363 · -3% | 46 · -5% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 82 · +15% | 12 · -35%* |
| D+fade | 54 · -15% | 80 · -6% | 104 · -15% | 134 · -20% | 138 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 84 · -11% | 126 · -15% | 197 · -10% | 279 · -9% | 318 · -11% | 48 · -5% |
| H6 | 101 · -17% | 167 · -13% | 239 · -8% | 327 · -8% | 369 · -7% | 44 · -17% |
| D | 97 · -7% | 154 · -8% | 231 · -4% | 327 · -7% | 370 · -9% | 43 · +19% |
| L | 97 · -4% | 146 · -15% | 220 · -10% | 305 · -9% | 356 · -11% | 53 · +17% |
| D+conf | 15 · -5%* | 23 · -14%* | 41 · -22% | 65 · -6% | 72 · -1% | 17 · -1%* |
| D+fade | 50 · -12% | 77 · -5% | 107 · -6% | 135 · -11% | 141 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 114 · -13% | 183 · -7% | 268 · -3% | 99 · -19% |
| H6 | 29 · -34%* | 98 · -22% | 156 · -14% | 220 · -10% | 315 · -12% | 98 · -1% |
| D | 31 · -32% | 105 · -13% | 163 · -9% | 234 · -14% | 318 · -9% | 95 · -14% |
| L | 34 · -49% | 107 · -11% | 165 · -6% | 239 · -12% | 326 · -9% | 84 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 43 · +11% | 61 · +16% | 30 · +14% |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 117 · -20% | 132 · -16% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.064 (n=188) | +0.022 (n=225) | +0.022 (n=230) | +0.000 (n=219) | -0.167 (n=42) | +0.021 (n=96) |
| spread · B | +0.021 (n=192) | +0.104 (n=231) | +0.044 (n=226) | +0.083 (n=228) | -0.250 (n=36) | +0.043 (n=92) |
| ml · A | -0.002 (n=190) | -0.002 (n=218) | -0.001 (n=227) | +0.000 (n=225) | -0.002 (n=44) | -0.002 (n=104) |
| ml · B | -0.005 (n=197) | -0.001 (n=239) | -0.001 (n=231) | +0.000 (n=220) | -0.004 (n=41) | -0.000 (n=107) |
| total · T | +0.921 (n=114) | +0.256 (n=156) | +0.092 (n=163) | +0.036 (n=165) | +0.038 (n=26) | +0.180 (n=89) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 367 | +0.034 (0.13) | – | – | – |
| spread · A · D | 413 | +0.113 (0.53) | – | – | – |
| spread · B · E | 367 | -0.013 (-0.06) | – | – | – |
| spread · B · D | 413 | -0.021 (-0.10) | – | – | – |
| ml · A · E | 366 | – | 0.2213 | 0.2114 | +0.0099 (2.62) |
| ml · A · D | 413 | – | 0.2225 | 0.2131 | +0.0094 (2.30) |
| ml · B · E | 366 | – | 0.2209 | 0.2114 | +0.0095 (2.17) |
| ml · B · D | 413 | – | 0.2223 | 0.2131 | +0.0092 (2.26) |
| total · T · E | 367 | +0.087 (0.30) | – | – | – |
| total · T · D | 413 | -0.314 (-1.27) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._