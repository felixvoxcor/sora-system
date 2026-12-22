# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **365** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · +1% | 108 · -5% | 166 · -6% | 246 · -12% | 284 · -9% | 40 · +0% |
| H6 | 62 · -11% | 117 · -9% | 200 · -3% | 284 · -6% | 317 · -6% | 48 · -1% |
| D | 72 · -5% | 125 · -9% | 202 · -3% | 273 · -4% | 327 · -4% | 38 · +0% |
| L | 81 · -20% | 139 · -11% | 194 · +1% | 276 · -1% | 314 · -2% | 48 · -20% |
| D+conf | 8 · +19%* | 19 · +21%* | 39 · +29% | 53 · +23% | 70 · +10% | 13 · +4%* |
| D+fade | 39 · -17% | 57 · -13% | 79 · -6% | 94 · -7% | 95 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 71 · -9% | 111 · -5% | 169 · -2% | 244 · -8% | 282 · -4% | 42 · -23% |
| H6 | 93 · +2% | 140 · -3% | 206 · -5% | 283 · -7% | 323 · -8% | 42 · -17% |
| D | 88 · +4% | 141 · -0% | 202 · -3% | 288 · -6% | 336 · -7% | 29 · -21%* |
| L | 82 · -7% | 132 · +1% | 201 · -8% | 257 · -5% | 309 · -7% | 53 · -25% |
| D+conf | 11 · +5%* | 24 · -12%* | 32 · -4% | 53 · -6% | 64 · -4% | 5 · +14%* |
| D+fade | 35 · +9% | 51 · +4% | 78 · -8% | 102 · -15% | 108 · -16% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -18% | 107 · -11% | 165 · -13% | 240 · -7% | 280 · -10% | 43 · +7% |
| H6 | 71 · -22% | 129 · -4% | 189 · -9% | 280 · -7% | 322 · -5% | 43 · -3% |
| D | 73 · -13% | 132 · -9% | 196 · -8% | 282 · -6% | 327 · -5% | 38 · -17% |
| L | 88 · -21% | 137 · -12% | 198 · -5% | 279 · -4% | 319 · -4% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 41 · +30% | 62 · +16% | 74 · +21% | 11 · -44%* |
| D+fade | 48 · -23% | 69 · -16% | 90 · -22% | 117 · -25% | 120 · -24% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 70 · -6% | 110 · -11% | 169 · -8% | 246 · -8% | 280 · -10% | 43 · -9% |
| H6 | 91 · -11% | 150 · -9% | 214 · -7% | 292 · -7% | 328 · -6% | 37 · -19% |
| D | 87 · +1% | 138 · -0% | 208 · -1% | 294 · -5% | 327 · -7% | 38 · +2% |
| L | 87 · +2% | 129 · -8% | 195 · -7% | 270 · -8% | 314 · -10% | 47 · +5% |
| D+conf | 12 · +18%* | 19 · +4%* | 35 · -18% | 57 · -3% | 61 · +1% | 17 · -1%* |
| D+fade | 46 · -9% | 69 · -0% | 96 · -6% | 122 · -11% | 126 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 107 · -11% | 166 · -7% | 242 · -3% | 82 · -30% |
| H6 | 26 · -34%* | 88 · -28% | 141 · -19% | 197 · -12% | 277 · -14% | 88 · +4% |
| D | 29 · -41%* | 93 · -22% | 146 · -14% | 209 · -19% | 284 · -11% | 81 · -8% |
| L | 31 · -57% | 96 · -18% | 146 · -11% | 213 · -15% | 290 · -12% | 72 · -21% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 27 · +13%* |
| D+fade | 20 · -43%* | 54 · -29% | 78 · -19% | 102 · -29% | 116 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.078 (n=166) | +0.015 (n=200) | +0.005 (n=202) | -0.005 (n=194) | -0.154 (n=39) | +0.000 (n=79) |
| spread · B | +0.047 (n=169) | +0.092 (n=206) | +0.030 (n=202) | +0.075 (n=201) | -0.375 (n=32) | +0.051 (n=78) |
| ml · A | -0.003 (n=165) | -0.003 (n=189) | -0.002 (n=196) | -0.000 (n=198) | -0.002 (n=41) | -0.003 (n=90) |
| ml · B | -0.006 (n=169) | -0.001 (n=214) | -0.001 (n=208) | +0.000 (n=195) | -0.006 (n=35) | -0.001 (n=96) |
| total · T | +0.935 (n=107) | +0.227 (n=141) | +0.089 (n=146) | +0.007 (n=146) | -0.087 (n=23) | +0.205 (n=78) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 324 | +0.011 (0.04) | – | – | – |
| spread · A · D | 365 | +0.077 (0.33) | – | – | – |
| spread · B · E | 324 | -0.013 (-0.05) | – | – | – |
| spread · B · D | 365 | +0.026 (0.12) | – | – | – |
| ml · A · E | 323 | – | 0.2223 | 0.2134 | +0.0089 (2.27) |
| ml · A · D | 365 | – | 0.2225 | 0.2142 | +0.0084 (1.99) |
| ml · B · E | 323 | – | 0.2215 | 0.2134 | +0.0081 (1.78) |
| ml · B · D | 365 | – | 0.2225 | 0.2142 | +0.0083 (1.92) |
| total · T · E | 324 | +0.011 (0.04) | – | – | – |
| total · T · D | 365 | -0.465 (-1.80) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._