# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **412** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 62 · -2% | 123 · -4% | 187 · -4% | 276 · -9% | 320 · -6% | 46 · +4% |
| H6 | 73 · -14% | 132 · -9% | 224 · -2% | 321 · -4% | 360 · -4% | 52 · -1% |
| D | 83 · -8% | 143 · -8% | 229 · -2% | 311 · -3% | 370 · -4% | 42 · +4% |
| L | 93 · -20% | 157 · -9% | 218 · +3% | 310 · +1% | 356 · -1% | 53 · -17% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 48 · -21% | 69 · -12% | 96 · -5% | 114 · -5% | 115 · -6% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -11% | 127 · -5% | 192 · -2% | 278 · -7% | 322 · -2% | 44 · -26% |
| H6 | 103 · -1% | 158 · -4% | 231 · -4% | 321 · -5% | 367 · -5% | 45 · -18% |
| D | 99 · +2% | 158 · -2% | 226 · -3% | 325 · -5% | 377 · -6% | 35 · -8% |
| L | 92 · -9% | 150 · -3% | 227 · -9% | 293 · -5% | 348 · -6% | 61 · -19% |
| D+conf | 12 · -3%* | 26 · -19%* | 36 · -10% | 60 · -7% | 71 · -6% | 6 · +27%* |
| D+fade | 42 · -0% | 62 · -5% | 92 · -9% | 118 · -13% | 125 · -15% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 66 · -22% | 123 · -17% | 189 · -14% | 270 · -6% | 315 · -9% | 50 · -8% |
| H6 | 83 · -18% | 144 · -4% | 217 · -7% | 317 · -6% | 364 · -5% | 48 · +8% |
| D | 83 · -8% | 152 · -7% | 226 · -6% | 320 · -5% | 371 · -5% | 41 · -12% |
| L | 100 · -10% | 157 · -9% | 224 · -2% | 316 · -3% | 362 · -3% | 46 · -5% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 82 · +15% | 12 · -35%* |
| D+fade | 54 · -15% | 80 · -6% | 104 · -15% | 134 · -20% | 138 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 84 · -11% | 126 · -15% | 197 · -10% | 278 · -9% | 317 · -10% | 48 · -5% |
| H6 | 101 · -17% | 167 · -13% | 239 · -8% | 326 · -8% | 368 · -7% | 44 · -17% |
| D | 97 · -7% | 154 · -8% | 231 · -4% | 326 · -7% | 369 · -9% | 43 · +19% |
| L | 97 · -4% | 146 · -15% | 220 · -10% | 304 · -9% | 355 · -11% | 53 · +17% |
| D+conf | 15 · -5%* | 23 · -14%* | 41 · -22% | 65 · -6% | 72 · -1% | 17 · -1%* |
| D+fade | 50 · -12% | 77 · -5% | 107 · -6% | 135 · -11% | 141 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 113 · -12% | 182 · -7% | 267 · -2% | 99 · -19% |
| H6 | 29 · -34%* | 98 · -22% | 156 · -14% | 219 · -9% | 314 · -12% | 98 · -1% |
| D | 31 · -32% | 105 · -13% | 163 · -9% | 234 · -14% | 317 · -8% | 95 · -14% |
| L | 34 · -49% | 107 · -11% | 165 · -6% | 238 · -12% | 325 · -9% | 84 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 43 · +11% | 60 · +18% | 30 · +14% |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 117 · -20% | 132 · -16% | 1 · -100%* |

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
| spread · A · E | 366 | +0.023 (0.09) | – | – | – |
| spread · A · D | 412 | +0.104 (0.49) | – | – | – |
| spread · B · E | 366 | -0.016 (-0.07) | – | – | – |
| spread · B · D | 412 | -0.021 (-0.10) | – | – | – |
| ml · A · E | 365 | – | 0.2215 | 0.2118 | +0.0097 (2.57) |
| ml · A · D | 412 | – | 0.2227 | 0.2135 | +0.0092 (2.25) |
| ml · B · E | 365 | – | 0.2213 | 0.2118 | +0.0095 (2.17) |
| ml · B · D | 412 | – | 0.2227 | 0.2135 | +0.0092 (2.27) |
| total · T · E | 366 | +0.088 (0.30) | – | – | – |
| total · T · D | 412 | -0.313 (-1.26) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._