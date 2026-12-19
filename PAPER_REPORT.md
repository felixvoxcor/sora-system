# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **333** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · +1% | 100 · -7% | 153 · -9% | 225 · -14% | 261 · -10% | 37 · -2% |
| H6 | 56 · -12% | 106 · -13% | 183 · -5% | 259 · -9% | 289 · -8% | 44 · -5% |
| D | 64 · -11% | 115 · -12% | 184 · -5% | 249 · -6% | 297 · -6% | 36 · +0% |
| L | 72 · -26% | 126 · -15% | 178 · -2% | 250 · -2% | 285 · -3% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 36 · +34% | 50 · +27% | 64 · +14% | 12 · -4%* |
| D+fade | 35 · -24% | 53 · -18% | 74 · -8% | 87 · -8% | 88 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -9% | 100 · -5% | 154 · -1% | 228 · -7% | 262 · -4% | 36 · -26% |
| H6 | 79 · +3% | 124 · -2% | 184 · -3% | 259 · -5% | 295 · -6% | 38 · -24% |
| D | 75 · +7% | 125 · +0% | 181 · -0% | 260 · -5% | 305 · -6% | 28 · -18%* |
| L | 70 · -8% | 116 · +1% | 179 · -6% | 235 · -3% | 282 · -6% | 48 · -29% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 49 · -2% | 60 · -1% | 5 · +14%* |
| D+fade | 30 · +8% | 45 · +1% | 69 · -7% | 92 · -16% | 97 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 52 · -21% | 99 · -9% | 151 · -14% | 221 · -10% | 260 · -12% | 38 · +9% |
| H6 | 66 · -25% | 116 · -11% | 173 · -12% | 259 · -7% | 293 · -5% | 40 · -11% |
| D | 66 · -28% | 121 · -18% | 179 · -12% | 258 · -6% | 298 · -5% | 35 · -27% |
| L | 80 · -33% | 122 · -21% | 178 · -8% | 254 · -4% | 291 · -5% | 38 · -7% |
| D+conf | 6 · +31%* | 23 · +47%* | 37 · +44% | 57 · +26% | 68 · +24% | 9 · -71%* |
| D+fade | 44 · -37% | 63 · -31% | 83 · -34% | 109 · -33% | 112 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -11% | 101 · -15% | 156 · -13% | 229 · -12% | 258 · -13% | 40 · -15% |
| H6 | 78 · -17% | 133 · -13% | 194 · -8% | 268 · -10% | 297 · -8% | 36 · -17% |
| D | 74 · -2% | 123 · -4% | 189 · -2% | 268 · -7% | 299 · -9% | 34 · -1% |
| L | 75 · -0% | 114 · -10% | 174 · -8% | 247 · -10% | 290 · -11% | 39 · +20% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 51 · -8% | 55 · -2% | 17 · -1%* |
| D+fade | 40 · -24% | 62 · -10% | 87 · -12% | 112 · -17% | 116 · -20% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 72 · -18% | 102 · -12% | 156 · -6% | 223 · -3% | 75 · -26% |
| H6 | 26 · -34%* | 83 · -29% | 134 · -19% | 183 · -9% | 254 · -11% | 79 · +2% |
| D | 29 · -41%* | 85 · -21% | 137 · -12% | 196 · -16% | 259 · -9% | 74 · -5% |
| L | 30 · -55% | 88 · -18% | 137 · -10% | 200 · -13% | 263 · -9% | 67 · -20% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 52 · +25% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 71 · -19% | 93 · -28% | 105 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.137 (n=153) | +0.033 (n=183) | -0.005 (n=184) | -0.011 (n=178) | -0.139 (n=36) | +0.014 (n=74) |
| spread · B | +0.084 (n=154) | +0.076 (n=184) | +0.039 (n=181) | +0.073 (n=179) | -0.200 (n=30) | +0.029 (n=69) |
| ml · A | -0.001 (n=151) | -0.003 (n=173) | -0.002 (n=179) | -0.001 (n=178) | -0.001 (n=37) | -0.004 (n=83) |
| ml · B | -0.005 (n=156) | -0.001 (n=194) | -0.001 (n=189) | -0.000 (n=174) | -0.002 (n=32) | -0.002 (n=87) |
| total · T | +0.990 (n=102) | +0.306 (n=134) | +0.109 (n=137) | +0.007 (n=137) | -0.087 (n=23) | +0.268 (n=71) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 298 | -0.026 (-0.09) | – | – | – |
| spread · A · D | 333 | -0.023 (-0.09) | – | – | – |
| spread · B · E | 298 | -0.094 (-0.36) | – | – | – |
| spread · B · D | 333 | +0.011 (0.05) | – | – | – |
| ml · A · E | 298 | – | 0.2234 | 0.2136 | +0.0098 (2.40) |
| ml · A · D | 333 | – | 0.2234 | 0.2130 | +0.0104 (2.41) |
| ml · B · E | 298 | – | 0.2230 | 0.2136 | +0.0094 (1.99) |
| ml · B · D | 333 | – | 0.2224 | 0.2130 | +0.0094 (2.11) |
| total · T · E | 298 | +0.062 (0.20) | – | – | – |
| total · T · D | 333 | -0.330 (-1.23) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._