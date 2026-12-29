# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **414** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -0% | 124 · -3% | 188 · -4% | 278 · -8% | 322 · -5% | 46 · +4% |
| H6 | 74 · -13% | 133 · -9% | 225 · -2% | 323 · -3% | 362 · -4% | 52 · -1% |
| D | 84 · -7% | 144 · -7% | 231 · -1% | 313 · -2% | 372 · -3% | 42 · +4% |
| L | 94 · -19% | 158 · -8% | 220 · +4% | 312 · +1% | 358 · -0% | 53 · -17% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 48 · -21% | 69 · -12% | 97 · -4% | 115 · -4% | 116 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -11% | 128 · -6% | 193 · -2% | 280 · -7% | 324 · -2% | 44 · -26% |
| H6 | 104 · -2% | 159 · -5% | 232 · -4% | 323 · -5% | 369 · -6% | 45 · -18% |
| D | 100 · +1% | 159 · -3% | 227 · -4% | 327 · -6% | 379 · -6% | 35 · -8% |
| L | 92 · -9% | 151 · -3% | 229 · -10% | 295 · -5% | 350 · -6% | 61 · -19% |
| D+conf | 13 · -11%* | 27 · -22%* | 37 · -12% | 61 · -9% | 72 · -7% | 6 · +27%* |
| D+fade | 42 · -0% | 62 · -5% | 92 · -9% | 118 · -13% | 125 · -15% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 67 · -23% | 124 · -18% | 190 · -15% | 272 · -6% | 317 · -9% | 50 · -8% |
| H6 | 84 · -19% | 145 · -5% | 219 · -7% | 319 · -6% | 366 · -5% | 48 · +8% |
| D | 84 · -9% | 154 · -6% | 228 · -6% | 322 · -5% | 373 · -5% | 41 · -12% |
| L | 101 · -11% | 159 · -8% | 226 · -2% | 318 · -3% | 364 · -3% | 46 · -5% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 82 · +15% | 12 · -35%* |
| D+fade | 54 · -15% | 81 · -4% | 105 · -13% | 135 · -19% | 139 · -19% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 84 · -11% | 127 · -16% | 198 · -10% | 280 · -9% | 319 · -11% | 48 · -5% |
| H6 | 102 · -18% | 168 · -13% | 240 · -9% | 328 · -8% | 370 · -7% | 44 · -17% |
| D | 98 · -8% | 155 · -9% | 232 · -4% | 328 · -7% | 371 · -9% | 43 · +19% |
| L | 97 · -4% | 147 · -16% | 221 · -11% | 306 · -10% | 357 · -11% | 53 · +17% |
| D+conf | 16 · -11%* | 24 · -18%* | 42 · -24% | 66 · -7% | 73 · -2% | 17 · -1%* |
| D+fade | 50 · -12% | 77 · -5% | 107 · -6% | 135 · -11% | 141 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 77 · -16% | 115 · -12% | 184 · -7% | 269 · -2% | 99 · -19% |
| H6 | 29 · -34%* | 98 · -22% | 156 · -14% | 221 · -9% | 316 · -12% | 98 · -1% |
| D | 31 · -32% | 105 · -13% | 164 · -8% | 235 · -14% | 319 · -8% | 95 · -14% |
| L | 34 · -49% | 107 · -11% | 166 · -6% | 240 · -12% | 327 · -9% | 84 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 27 · +13%* | 44 · +13% | 62 · +17% | 30 · +14% |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 117 · -20% | 132 · -16% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.064 (n=188) | +0.022 (n=225) | +0.022 (n=231) | +0.000 (n=220) | -0.167 (n=42) | +0.021 (n=97) |
| spread · B | +0.026 (n=193) | +0.108 (n=232) | +0.044 (n=227) | +0.083 (n=229) | -0.243 (n=37) | +0.043 (n=92) |
| ml · A | -0.002 (n=190) | -0.003 (n=219) | -0.001 (n=228) | +0.000 (n=226) | -0.002 (n=44) | -0.002 (n=105) |
| ml · B | -0.005 (n=198) | -0.001 (n=240) | -0.001 (n=232) | +0.000 (n=221) | -0.004 (n=42) | -0.000 (n=107) |
| total · T | +0.922 (n=115) | +0.256 (n=156) | +0.091 (n=164) | +0.036 (n=166) | +0.037 (n=27) | +0.180 (n=89) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 368 | +0.048 (0.19) | – | – | – |
| spread · A · D | 414 | +0.129 (0.61) | – | – | – |
| spread · B · E | 368 | -0.023 (-0.10) | – | – | – |
| spread · B · D | 414 | -0.038 (-0.17) | – | – | – |
| ml · A · E | 367 | – | 0.2217 | 0.2119 | +0.0097 (2.59) |
| ml · A · D | 414 | – | 0.2228 | 0.2137 | +0.0091 (2.23) |
| ml · B · E | 367 | – | 0.2218 | 0.2119 | +0.0099 (2.25) |
| ml · B · D | 414 | – | 0.2233 | 0.2137 | +0.0095 (2.35) |
| total · T · E | 368 | +0.105 (0.36) | – | – | – |
| total · T · D | 414 | -0.303 (-1.22) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._