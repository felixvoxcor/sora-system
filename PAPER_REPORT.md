# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **360** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · +1% | 108 · -5% | 164 · -7% | 243 · -14% | 281 · -10% | 39 · +3% |
| H6 | 61 · -13% | 115 · -11% | 197 · -4% | 280 · -7% | 312 · -7% | 48 · -1% |
| D | 70 · -7% | 123 · -10% | 199 · -4% | 269 · -5% | 322 · -5% | 38 · +0% |
| L | 79 · -23% | 137 · -12% | 191 · -0% | 272 · -1% | 309 · -3% | 48 · -20% |
| D+conf | 8 · +19%* | 19 · +21%* | 39 · +29% | 53 · +23% | 69 · +9% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 78 · -8% | 92 · -7% | 93 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 70 · -10% | 108 · -6% | 166 · -2% | 241 · -8% | 279 · -4% | 41 · -21% |
| H6 | 89 · -0% | 136 · -4% | 201 · -6% | 278 · -7% | 318 · -8% | 42 · -17% |
| D | 85 · +3% | 138 · -1% | 198 · -3% | 284 · -6% | 331 · -7% | 29 · -21%* |
| L | 80 · -10% | 130 · -1% | 197 · -9% | 253 · -5% | 305 · -7% | 52 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 32 · -4% | 53 · -6% | 64 · -4% | 5 · +14%* |
| D+fade | 34 · +12% | 50 · +6% | 76 · -5% | 100 · -13% | 105 · -15% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -18% | 107 · -11% | 162 · -15% | 237 · -9% | 277 · -11% | 42 · +6% |
| H6 | 70 · -23% | 126 · -8% | 186 · -11% | 277 · -9% | 317 · -6% | 43 · -3% |
| D | 71 · -18% | 129 · -14% | 193 · -11% | 277 · -7% | 322 · -6% | 38 · -17% |
| L | 86 · -25% | 134 · -17% | 195 · -8% | 274 · -5% | 314 · -5% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 41 · +30% | 61 · +18% | 73 · +23% | 11 · -44%* |
| D+fade | 47 · -29% | 67 · -24% | 88 · -29% | 115 · -30% | 118 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -13% | 108 · -15% | 166 · -10% | 243 · -9% | 276 · -12% | 43 · -9% |
| H6 | 87 · -16% | 146 · -12% | 209 · -9% | 287 · -9% | 323 · -8% | 37 · -19% |
| D | 84 · -2% | 135 · -2% | 204 · -2% | 290 · -6% | 323 · -8% | 37 · -5% |
| L | 85 · -1% | 127 · -11% | 191 · -9% | 266 · -8% | 310 · -10% | 46 · +7% |
| D+conf | 12 · +18%* | 19 · +4%* | 35 · -18% | 57 · -3% | 61 · +1% | 17 · -1%* |
| D+fade | 44 · -14% | 67 · -3% | 93 · -8% | 119 · -13% | 123 · -16% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 107 · -11% | 165 · -8% | 238 · -5% | 82 · -30% |
| H6 | 26 · -34%* | 88 · -28% | 140 · -20% | 195 · -12% | 272 · -14% | 88 · +4% |
| D | 29 · -41%* | 92 · -23% | 145 · -14% | 208 · -19% | 282 · -12% | 78 · -5% |
| L | 31 · -57% | 95 · -20% | 145 · -12% | 212 · -15% | 288 · -12% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 27 · +13%* |
| D+fade | 20 · -43%* | 53 · -32% | 77 · -21% | 101 · -30% | 115 · -25% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.067 (n=164) | +0.005 (n=197) | +0.000 (n=199) | -0.010 (n=191) | -0.154 (n=39) | +0.000 (n=78) |
| spread · B | +0.072 (n=166) | +0.080 (n=201) | +0.020 (n=198) | +0.066 (n=197) | -0.375 (n=32) | +0.039 (n=76) |
| ml · A | -0.003 (n=162) | -0.003 (n=186) | -0.002 (n=193) | -0.000 (n=195) | -0.002 (n=41) | -0.004 (n=88) |
| ml · B | -0.005 (n=166) | -0.001 (n=209) | -0.001 (n=204) | -0.000 (n=191) | -0.006 (n=35) | -0.001 (n=93) |
| total · T | +0.935 (n=107) | +0.243 (n=140) | +0.097 (n=145) | +0.007 (n=145) | -0.087 (n=23) | +0.221 (n=77) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 320 | -0.025 (-0.09) | – | – | – |
| spread · A · D | 360 | +0.022 (0.09) | – | – | – |
| spread · B · E | 320 | -0.052 (-0.21) | – | – | – |
| spread · B · D | 360 | +0.006 (0.03) | – | – | – |
| ml · A · E | 319 | – | 0.2217 | 0.2123 | +0.0094 (2.40) |
| ml · A · D | 360 | – | 0.2226 | 0.2133 | +0.0093 (2.21) |
| ml · B · E | 319 | – | 0.2212 | 0.2123 | +0.0090 (1.96) |
| ml · B · D | 360 | – | 0.2223 | 0.2133 | +0.0090 (2.06) |
| total · T · E | 320 | -0.020 (-0.07) | – | – | – |
| total · T · D | 360 | -0.485 (-1.88) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._