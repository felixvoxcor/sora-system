# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **356** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · +1% | 106 · -5% | 162 · -7% | 240 · -13% | 278 · -9% | 39 · +3% |
| H6 | 61 · -13% | 113 · -11% | 194 · -4% | 277 · -6% | 309 · -6% | 47 · +1% |
| D | 70 · -7% | 122 · -11% | 196 · -4% | 266 · -5% | 319 · -5% | 37 · +3% |
| L | 79 · -23% | 135 · -13% | 188 · +0% | 269 · -1% | 306 · -2% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 38 · +32% | 52 · +26% | 68 · +10% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 77 · -6% | 91 · -6% | 92 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -12% | 107 · -7% | 164 · -3% | 238 · -9% | 276 · -5% | 41 · -21% |
| H6 | 87 · -0% | 132 · -4% | 197 · -6% | 274 · -7% | 314 · -8% | 42 · -17% |
| D | 83 · +3% | 135 · -1% | 194 · -3% | 280 · -6% | 327 · -7% | 29 · -21%* |
| L | 78 · -10% | 127 · +0% | 194 · -8% | 250 · -5% | 301 · -7% | 52 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 32 · -4% | 53 · -6% | 64 · -4% | 5 · +14%* |
| D+fade | 34 · +12% | 49 · +4% | 74 · -5% | 98 · -13% | 103 · -15% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -18% | 106 · -10% | 160 · -15% | 234 · -8% | 274 · -11% | 42 · +6% |
| H6 | 70 · -23% | 124 · -8% | 183 · -11% | 274 · -9% | 313 · -5% | 43 · -3% |
| D | 71 · -18% | 128 · -15% | 190 · -11% | 274 · -7% | 318 · -5% | 38 · -17% |
| L | 86 · -25% | 133 · -18% | 192 · -8% | 271 · -5% | 310 · -4% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 40 · +33% | 60 · +20% | 72 · +24% | 11 · -44%* |
| D+fade | 47 · -29% | 66 · -26% | 86 · -30% | 113 · -30% | 116 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -13% | 107 · -16% | 164 · -11% | 241 · -10% | 273 · -12% | 43 · -9% |
| H6 | 85 · -16% | 142 · -12% | 205 · -9% | 283 · -9% | 319 · -8% | 37 · -19% |
| D | 82 · -2% | 132 · -2% | 200 · -2% | 286 · -6% | 319 · -8% | 37 · -5% |
| L | 83 · -1% | 124 · -10% | 188 · -8% | 262 · -9% | 306 · -10% | 46 · +7% |
| D+conf | 12 · +18%* | 19 · +4%* | 35 · -18% | 57 · -3% | 61 · +1% | 17 · -1%* |
| D+fade | 43 · -16% | 65 · -6% | 90 · -9% | 116 · -14% | 120 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 106 · -10% | 164 · -7% | 236 · -4% | 81 · -29% |
| H6 | 26 · -34%* | 88 · -28% | 140 · -20% | 194 · -11% | 271 · -13% | 85 · +6% |
| D | 29 · -41%* | 92 · -23% | 144 · -14% | 207 · -19% | 280 · -11% | 76 · -2% |
| L | 31 · -57% | 95 · -20% | 144 · -11% | 210 · -15% | 284 · -11% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 53 · -32% | 76 · -20% | 100 · -29% | 114 · -25% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.068 (n=162) | +0.010 (n=194) | +0.010 (n=196) | -0.005 (n=188) | -0.132 (n=38) | +0.013 (n=77) |
| spread · B | +0.073 (n=164) | +0.076 (n=197) | +0.021 (n=194) | +0.072 (n=194) | -0.375 (n=32) | +0.041 (n=74) |
| ml · A | -0.003 (n=160) | -0.003 (n=183) | -0.002 (n=190) | -0.000 (n=192) | -0.001 (n=40) | -0.004 (n=86) |
| ml · B | -0.005 (n=164) | -0.001 (n=205) | -0.001 (n=200) | -0.000 (n=188) | -0.006 (n=35) | -0.001 (n=90) |
| total · T | +0.915 (n=106) | +0.243 (n=140) | +0.090 (n=144) | +0.000 (n=144) | -0.087 (n=23) | +0.211 (n=76) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 317 | -0.030 (-0.11) | – | – | – |
| spread · A · D | 356 | +0.029 (0.12) | – | – | – |
| spread · B · E | 317 | -0.070 (-0.29) | – | – | – |
| spread · B · D | 356 | +0.026 (0.11) | – | – | – |
| ml · A · E | 316 | – | 0.2216 | 0.2123 | +0.0093 (2.36) |
| ml · A · D | 356 | – | 0.2231 | 0.2138 | +0.0093 (2.19) |
| ml · B · E | 316 | – | 0.2218 | 0.2123 | +0.0095 (2.06) |
| ml · B · D | 356 | – | 0.2231 | 0.2138 | +0.0094 (2.14) |
| total · T · E | 317 | -0.007 (-0.02) | – | – | – |
| total · T · D | 356 | -0.460 (-1.78) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._