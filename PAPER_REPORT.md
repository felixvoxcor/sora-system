# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **408** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 61 · -3% | 122 · -5% | 186 · -5% | 275 · -9% | 317 · -6% | 45 · +2% |
| H6 | 72 · -16% | 131 · -10% | 222 · -3% | 318 · -4% | 356 · -4% | 52 · -1% |
| D | 82 · -9% | 142 · -9% | 228 · -2% | 308 · -3% | 367 · -4% | 41 · +2% |
| L | 92 · -22% | 156 · -10% | 217 · +3% | 308 · +0% | 353 · -1% | 52 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 47 · -23% | 68 · -14% | 95 · -6% | 112 · -7% | 113 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 83 · -11% | 125 · -5% | 190 · -2% | 276 · -7% | 318 · -2% | 44 · -26% |
| H6 | 102 · -2% | 156 · -4% | 229 · -4% | 319 · -5% | 364 · -5% | 44 · -17% |
| D | 97 · +2% | 156 · -2% | 224 · -3% | 322 · -5% | 374 · -6% | 34 · -11% |
| L | 90 · -9% | 148 · -3% | 225 · -9% | 290 · -5% | 345 · -6% | 60 · -21% |
| D+conf | 11 · +5%* | 25 · -16%* | 35 · -7% | 59 · -6% | 70 · -4% | 6 · +27%* |
| D+fade | 41 · -3% | 61 · -7% | 91 · -10% | 116 · -15% | 123 · -17% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -21% | 122 · -17% | 188 · -14% | 269 · -6% | 313 · -8% | 48 · -4% |
| H6 | 82 · -17% | 143 · -3% | 215 · -7% | 315 · -6% | 360 · -5% | 48 · +8% |
| D | 82 · -7% | 151 · -7% | 225 · -6% | 318 · -5% | 367 · -5% | 41 · -12% |
| L | 99 · -9% | 156 · -8% | 223 · -2% | 314 · -3% | 359 · -3% | 45 · -2% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 81 · +16% | 12 · -35%* |
| D+fade | 54 · -15% | 80 · -6% | 104 · -15% | 134 · -20% | 138 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 82 · -9% | 124 · -14% | 195 · -9% | 275 · -8% | 313 · -10% | 48 · -5% |
| H6 | 100 · -16% | 165 · -12% | 237 · -7% | 324 · -7% | 364 · -7% | 44 · -17% |
| D | 95 · -5% | 152 · -7% | 229 · -3% | 323 · -7% | 365 · -9% | 43 · +19% |
| L | 96 · -3% | 144 · -14% | 218 · -10% | 302 · -9% | 351 · -11% | 53 · +17% |
| D+conf | 14 · +2%* | 22 · -10%* | 40 · -21% | 64 · -4% | 71 · +1% | 17 · -1%* |
| D+fade | 50 · -12% | 77 · -5% | 107 · -6% | 134 · -11% | 140 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 113 · -12% | 181 · -6% | 265 · -2% | 97 · -19% |
| H6 | 29 · -34%* | 98 · -22% | 156 · -14% | 218 · -9% | 312 · -12% | 96 · +2% |
| D | 31 · -32% | 105 · -13% | 163 · -9% | 234 · -14% | 316 · -9% | 92 · -13% |
| L | 34 · -49% | 107 · -11% | 165 · -6% | 238 · -12% | 323 · -10% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 43 · +11% | 60 · +18% | 29 · +18%* |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 117 · -20% | 131 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.075 (n=186) | +0.023 (n=222) | +0.026 (n=228) | +0.000 (n=217) | -0.167 (n=42) | +0.042 (n=95) |
| spread · B | +0.032 (n=190) | +0.118 (n=229) | +0.054 (n=224) | +0.084 (n=225) | -0.257 (n=35) | +0.066 (n=91) |
| ml · A | -0.002 (n=188) | -0.002 (n=215) | -0.001 (n=225) | +0.000 (n=223) | -0.002 (n=44) | -0.002 (n=104) |
| ml · B | -0.005 (n=195) | -0.001 (n=237) | -0.001 (n=229) | +0.000 (n=218) | -0.004 (n=40) | -0.000 (n=107) |
| total · T | +0.920 (n=113) | +0.256 (n=156) | +0.092 (n=163) | +0.036 (n=165) | +0.038 (n=26) | +0.180 (n=89) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 362 | +0.017 (0.07) | – | – | – |
| spread · A · D | 408 | +0.101 (0.47) | – | – | – |
| spread · B · E | 362 | -0.012 (-0.05) | – | – | – |
| spread · B · D | 408 | -0.019 (-0.09) | – | – | – |
| ml · A · E | 361 | – | 0.2223 | 0.2130 | +0.0093 (2.45) |
| ml · A · D | 408 | – | 0.2234 | 0.2144 | +0.0090 (2.18) |
| ml · B · E | 361 | – | 0.2220 | 0.2130 | +0.0090 (2.04) |
| ml · B · D | 408 | – | 0.2233 | 0.2144 | +0.0089 (2.17) |
| total · T · E | 362 | +0.087 (0.30) | – | – | – |
| total · T · D | 408 | -0.320 (-1.29) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._