# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **410** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 62 · -2% | 123 · -4% | 187 · -4% | 276 · -9% | 319 · -6% | 45 · +2% |
| H6 | 73 · -14% | 132 · -9% | 223 · -3% | 320 · -4% | 358 · -4% | 52 · -1% |
| D | 83 · -8% | 143 · -8% | 229 · -2% | 310 · -3% | 369 · -4% | 41 · +2% |
| L | 93 · -20% | 157 · -9% | 218 · +3% | 309 · +1% | 355 · -1% | 52 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 48 · -21% | 69 · -12% | 96 · -5% | 113 · -6% | 114 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 84 · -9% | 126 · -5% | 191 · -1% | 277 · -6% | 320 · -2% | 44 · -26% |
| H6 | 103 · -1% | 157 · -4% | 230 · -4% | 320 · -4% | 365 · -5% | 45 · -18% |
| D | 98 · +3% | 157 · -2% | 225 · -3% | 323 · -5% | 375 · -6% | 35 · -8% |
| L | 91 · -8% | 149 · -2% | 226 · -8% | 291 · -5% | 346 · -6% | 61 · -19% |
| D+conf | 11 · +5%* | 25 · -16%* | 35 · -7% | 59 · -6% | 70 · -4% | 6 · +27%* |
| D+fade | 42 · -0% | 62 · -5% | 92 · -9% | 117 · -14% | 124 · -16% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 66 · -22% | 123 · -17% | 189 · -14% | 270 · -6% | 314 · -9% | 49 · -6% |
| H6 | 83 · -18% | 144 · -4% | 216 · -7% | 316 · -7% | 362 · -5% | 48 · +8% |
| D | 83 · -8% | 152 · -7% | 226 · -6% | 319 · -6% | 369 · -5% | 41 · -12% |
| L | 100 · -10% | 157 · -9% | 224 · -2% | 315 · -3% | 360 · -3% | 46 · -5% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 82 · +15% | 12 · -35%* |
| D+fade | 54 · -15% | 80 · -6% | 104 · -15% | 134 · -20% | 138 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 83 · -10% | 125 · -15% | 196 · -9% | 277 · -8% | 315 · -10% | 48 · -5% |
| H6 | 101 · -17% | 166 · -12% | 238 · -8% | 325 · -7% | 366 · -7% | 44 · -17% |
| D | 96 · -6% | 153 · -7% | 230 · -3% | 325 · -7% | 367 · -9% | 43 · +19% |
| L | 97 · -4% | 145 · -15% | 219 · -10% | 303 · -9% | 353 · -11% | 53 · +17% |
| D+conf | 14 · +2%* | 22 · -10%* | 40 · -21% | 64 · -4% | 71 · +1% | 17 · -1%* |
| D+fade | 50 · -12% | 77 · -5% | 107 · -6% | 135 · -11% | 141 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 113 · -12% | 182 · -7% | 267 · -2% | 97 · -19% |
| H6 | 29 · -34%* | 98 · -22% | 156 · -14% | 219 · -9% | 313 · -12% | 97 · +0% |
| D | 31 · -32% | 105 · -13% | 163 · -9% | 234 · -14% | 316 · -9% | 94 · -13% |
| L | 34 · -49% | 107 · -11% | 165 · -6% | 238 · -12% | 324 · -9% | 83 · -17% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 43 · +11% | 60 · +18% | 30 · +14% |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 117 · -20% | 131 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.059 (n=187) | +0.013 (n=223) | +0.017 (n=229) | +0.000 (n=218) | -0.167 (n=42) | +0.021 (n=96) |
| spread · B | +0.016 (n=191) | +0.109 (n=230) | +0.044 (n=225) | +0.084 (n=226) | -0.257 (n=35) | +0.043 (n=92) |
| ml · A | -0.002 (n=189) | -0.003 (n=216) | -0.001 (n=226) | +0.000 (n=224) | -0.002 (n=44) | -0.002 (n=104) |
| ml · B | -0.005 (n=196) | -0.001 (n=238) | -0.001 (n=230) | +0.000 (n=219) | -0.004 (n=40) | -0.000 (n=107) |
| total · T | +0.920 (n=113) | +0.256 (n=156) | +0.092 (n=163) | +0.036 (n=165) | +0.038 (n=26) | +0.180 (n=89) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 364 | +0.026 (0.10) | – | – | – |
| spread · A · D | 410 | +0.105 (0.49) | – | – | – |
| spread · B · E | 364 | -0.003 (-0.01) | – | – | – |
| spread · B · D | 410 | -0.011 (-0.05) | – | – | – |
| ml · A · E | 363 | – | 0.2222 | 0.2125 | +0.0097 (2.56) |
| ml · A · D | 410 | – | 0.2233 | 0.2140 | +0.0093 (2.27) |
| ml · B · E | 363 | – | 0.2218 | 0.2125 | +0.0092 (2.09) |
| ml · B · D | 410 | – | 0.2231 | 0.2140 | +0.0090 (2.22) |
| total · T · E | 364 | +0.086 (0.29) | – | – | – |
| total · T · D | 410 | -0.317 (-1.28) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._