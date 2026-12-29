# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **411** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 62 · -2% | 123 · -4% | 187 · -4% | 276 · -9% | 319 · -6% | 46 · +4% |
| H6 | 73 · -14% | 132 · -9% | 224 · -2% | 321 · -4% | 359 · -4% | 52 · -1% |
| D | 83 · -8% | 143 · -8% | 229 · -2% | 311 · -3% | 370 · -4% | 41 · +2% |
| L | 93 · -20% | 157 · -9% | 218 · +3% | 310 · +1% | 356 · -1% | 52 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 48 · -21% | 69 · -12% | 96 · -5% | 114 · -5% | 115 · -6% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -11% | 127 · -5% | 192 · -2% | 278 · -7% | 321 · -2% | 44 · -26% |
| H6 | 103 · -1% | 158 · -4% | 231 · -4% | 321 · -5% | 366 · -6% | 45 · -18% |
| D | 99 · +2% | 158 · -2% | 226 · -3% | 324 · -5% | 376 · -6% | 35 · -8% |
| L | 92 · -9% | 150 · -3% | 227 · -9% | 292 · -5% | 347 · -6% | 61 · -19% |
| D+conf | 12 · -3%* | 26 · -19%* | 36 · -10% | 60 · -7% | 71 · -6% | 6 · +27%* |
| D+fade | 42 · -0% | 62 · -5% | 92 · -9% | 117 · -14% | 124 · -16% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 66 · -22% | 123 · -17% | 189 · -14% | 270 · -6% | 314 · -9% | 50 · -8% |
| H6 | 83 · -18% | 144 · -4% | 217 · -7% | 317 · -6% | 363 · -5% | 48 · +8% |
| D | 83 · -8% | 152 · -7% | 226 · -6% | 320 · -5% | 370 · -5% | 41 · -12% |
| L | 100 · -10% | 157 · -9% | 224 · -2% | 316 · -3% | 361 · -3% | 46 · -5% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 82 · +15% | 12 · -35%* |
| D+fade | 54 · -15% | 80 · -6% | 104 · -15% | 134 · -20% | 138 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 84 · -11% | 126 · -15% | 197 · -10% | 278 · -9% | 316 · -10% | 48 · -5% |
| H6 | 101 · -17% | 167 · -13% | 239 · -8% | 326 · -8% | 367 · -7% | 44 · -17% |
| D | 97 · -7% | 154 · -8% | 231 · -4% | 326 · -7% | 368 · -9% | 43 · +19% |
| L | 97 · -4% | 146 · -15% | 220 · -10% | 304 · -9% | 354 · -11% | 53 · +17% |
| D+conf | 15 · -5%* | 23 · -14%* | 41 · -22% | 65 · -6% | 72 · -1% | 17 · -1%* |
| D+fade | 50 · -12% | 77 · -5% | 107 · -6% | 135 · -11% | 141 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 113 · -12% | 182 · -7% | 267 · -2% | 98 · -20% |
| H6 | 29 · -34%* | 98 · -22% | 156 · -14% | 219 · -9% | 313 · -12% | 98 · -1% |
| D | 31 · -32% | 105 · -13% | 163 · -9% | 234 · -14% | 316 · -9% | 95 · -14% |
| L | 34 · -49% | 107 · -11% | 165 · -6% | 238 · -12% | 324 · -9% | 84 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 43 · +11% | 60 · +18% | 30 · +14% |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 117 · -20% | 131 · -17% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.059 (n=187) | +0.018 (n=224) | +0.017 (n=229) | +0.000 (n=218) | -0.167 (n=42) | +0.021 (n=96) |
| spread · B | +0.021 (n=192) | +0.104 (n=231) | +0.044 (n=226) | +0.084 (n=227) | -0.250 (n=36) | +0.043 (n=92) |
| ml · A | -0.002 (n=189) | -0.003 (n=217) | -0.001 (n=226) | +0.000 (n=224) | -0.002 (n=44) | -0.002 (n=104) |
| ml · B | -0.005 (n=197) | -0.001 (n=239) | -0.001 (n=231) | +0.000 (n=220) | -0.004 (n=41) | -0.000 (n=107) |
| total · T | +0.920 (n=113) | +0.256 (n=156) | +0.092 (n=163) | +0.036 (n=165) | +0.038 (n=26) | +0.180 (n=89) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 365 | +0.025 (0.10) | – | – | – |
| spread · A · D | 411 | +0.105 (0.49) | – | – | – |
| spread · B · E | 365 | -0.016 (-0.07) | – | – | – |
| spread · B · D | 411 | -0.022 (-0.10) | – | – | – |
| ml · A · E | 364 | – | 0.2219 | 0.2122 | +0.0097 (2.56) |
| ml · A · D | 411 | – | 0.2231 | 0.2139 | +0.0092 (2.25) |
| ml · B · E | 364 | – | 0.2218 | 0.2122 | +0.0096 (2.17) |
| ml · B · D | 411 | – | 0.2231 | 0.2139 | +0.0093 (2.28) |
| total · T · E | 365 | +0.085 (0.29) | – | – | – |
| total · T · D | 411 | -0.319 (-1.29) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._