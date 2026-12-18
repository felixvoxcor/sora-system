# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **330** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -1% | 99 · -8% | 152 · -10% | 222 · -16% | 258 · -11% | 37 · -2% |
| H6 | 56 · -12% | 105 · -13% | 181 · -6% | 257 · -10% | 286 · -9% | 44 · -5% |
| D | 64 · -11% | 115 · -12% | 182 · -6% | 246 · -7% | 294 · -6% | 36 · +0% |
| L | 72 · -26% | 125 · -16% | 175 · -3% | 247 · -3% | 282 · -4% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 35 · +32% | 49 · +26% | 63 · +13% | 12 · -4%* |
| D+fade | 35 · -24% | 53 · -18% | 73 · -9% | 86 · -10% | 87 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 62 · -11% | 99 · -6% | 152 · -2% | 226 · -8% | 260 · -5% | 35 · -24% |
| H6 | 78 · +2% | 123 · -3% | 183 · -4% | 257 · -5% | 293 · -6% | 37 · -27% |
| D | 74 · +6% | 123 · -1% | 179 · -1% | 258 · -5% | 302 · -6% | 28 · -18%* |
| L | 69 · -9% | 114 · -0% | 177 · -7% | 232 · -4% | 279 · -7% | 48 · -29% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 48 · -4% | 59 · -3% | 5 · +14%* |
| D+fade | 29 · +5%* | 44 · -1% | 68 · -8% | 91 · -17% | 96 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · -25% | 98 · -12% | 150 · -15% | 218 · -12% | 257 · -15% | 38 · +9% |
| H6 | 66 · -25% | 115 · -12% | 171 · -14% | 257 · -8% | 290 · -7% | 40 · -11% |
| D | 66 · -28% | 121 · -18% | 177 · -13% | 255 · -8% | 295 · -7% | 35 · -27% |
| L | 80 · -33% | 121 · -24% | 175 · -11% | 251 · -6% | 288 · -7% | 38 · -7% |
| D+conf | 6 · +31%* | 23 · +47%* | 36 · +41% | 56 · +24% | 67 · +22% | 9 · -71%* |
| D+fade | 44 · -37% | 63 · -31% | 82 · -36% | 108 · -34% | 111 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 62 · -13% | 100 · -16% | 155 · -14% | 226 · -13% | 255 · -14% | 40 · -15% |
| H6 | 77 · -19% | 132 · -14% | 193 · -9% | 266 · -10% | 295 · -8% | 35 · -14% |
| D | 73 · -4% | 121 · -6% | 187 · -4% | 265 · -7% | 296 · -9% | 34 · -1% |
| L | 74 · -2% | 112 · -13% | 172 · -10% | 245 · -11% | 287 · -14% | 39 · +20% |
| D+conf | 10 · +29%* | 16 · -0%* | 31 · -20% | 50 · -11% | 54 · -5% | 17 · -1%* |
| D+fade | 39 · -28% | 61 · -13% | 86 · -14% | 111 · -18% | 115 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 72 · -18% | 102 · -12% | 156 · -6% | 223 · -3% | 72 · -26% |
| H6 | 26 · -34%* | 83 · -29% | 134 · -19% | 182 · -9% | 252 · -11% | 78 · +3% |
| D | 29 · -41%* | 85 · -21% | 137 · -12% | 195 · -16% | 258 · -8% | 72 · -7% |
| L | 30 · -55% | 88 · -18% | 137 · -10% | 200 · -13% | 261 · -9% | 66 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 52 · +25% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 71 · -19% | 92 · -27% | 104 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.112 (n=152) | +0.022 (n=181) | -0.011 (n=182) | -0.017 (n=175) | -0.171 (n=35) | +0.014 (n=73) |
| spread · B | +0.066 (n=152) | +0.071 (n=183) | +0.034 (n=179) | +0.068 (n=177) | -0.241 (n=29) | +0.029 (n=68) |
| ml · A | -0.001 (n=150) | -0.003 (n=171) | -0.002 (n=177) | -0.001 (n=175) | -0.002 (n=36) | -0.004 (n=82) |
| ml · B | -0.005 (n=155) | -0.001 (n=193) | -0.001 (n=187) | -0.000 (n=172) | -0.002 (n=31) | -0.002 (n=86) |
| total · T | +0.990 (n=102) | +0.306 (n=134) | +0.109 (n=137) | +0.007 (n=137) | -0.087 (n=23) | +0.268 (n=71) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 295 | -0.078 (-0.27) | – | – | – |
| spread · A · D | 330 | -0.048 (-0.19) | – | – | – |
| spread · B · E | 295 | -0.128 (-0.49) | – | – | – |
| spread · B · D | 330 | -0.020 (-0.08) | – | – | – |
| ml · A · E | 295 | – | 0.2222 | 0.2115 | +0.0107 (2.64) |
| ml · A · D | 330 | – | 0.2224 | 0.2112 | +0.0111 (2.57) |
| ml · B · E | 295 | – | 0.2215 | 0.2115 | +0.0100 (2.11) |
| ml · B · D | 330 | – | 0.2214 | 0.2112 | +0.0102 (2.28) |
| total · T · E | 295 | +0.066 (0.21) | – | – | – |
| total · T · D | 330 | -0.329 (-1.23) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._