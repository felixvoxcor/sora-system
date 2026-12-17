# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **328** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 47 · -3% | 98 · -9% | 151 · -10% | 221 · -16% | 257 · -12% | 37 · -2% |
| H6 | 54 · -13% | 103 · -14% | 179 · -7% | 255 · -10% | 284 · -10% | 44 · -5% |
| D | 63 · -12% | 113 · -13% | 180 · -6% | 244 · -7% | 292 · -7% | 36 · +0% |
| L | 71 · -28% | 123 · -16% | 173 · -3% | 245 · -3% | 280 · -4% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 35 · +32% | 49 · +26% | 63 · +13% | 12 · -4%* |
| D+fade | 34 · -27% | 52 · -20% | 72 · -11% | 85 · -11% | 86 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 61 · -13% | 98 · -7% | 151 · -3% | 225 · -8% | 259 · -5% | 35 · -24% |
| H6 | 76 · +2% | 121 · -3% | 181 · -4% | 255 · -5% | 291 · -6% | 37 · -27% |
| D | 72 · +6% | 121 · -1% | 177 · -1% | 256 · -5% | 300 · -6% | 28 · -18%* |
| L | 67 · -9% | 112 · -0% | 175 · -7% | 230 · -4% | 277 · -7% | 48 · -29% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 48 · -4% | 59 · -3% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 67 · -10% | 90 · -18% | 95 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 50 · -24% | 97 · -11% | 149 · -15% | 217 · -12% | 256 · -14% | 38 · +9% |
| H6 | 65 · -24% | 113 · -10% | 169 · -13% | 255 · -8% | 288 · -6% | 40 · -11% |
| D | 65 · -27% | 119 · -17% | 175 · -12% | 253 · -7% | 293 · -7% | 35 · -27% |
| L | 79 · -32% | 119 · -22% | 173 · -10% | 249 · -6% | 286 · -6% | 38 · -7% |
| D+conf | 6 · +31%* | 23 · +47%* | 36 · +41% | 56 · +24% | 67 · +22% | 9 · -71%* |
| D+fade | 43 · -35% | 62 · -30% | 81 · -35% | 107 · -34% | 110 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 61 · -12% | 99 · -15% | 154 · -13% | 225 · -12% | 254 · -14% | 40 · -15% |
| H6 | 75 · -17% | 130 · -13% | 191 · -8% | 264 · -10% | 293 · -8% | 35 · -14% |
| D | 71 · -2% | 119 · -5% | 185 · -3% | 263 · -7% | 294 · -9% | 34 · -1% |
| L | 72 · +0% | 110 · -11% | 170 · -8% | 243 · -10% | 285 · -13% | 39 · +20% |
| D+conf | 10 · +29%* | 16 · -0%* | 31 · -20% | 50 · -11% | 54 · -5% | 17 · -1%* |
| D+fade | 38 · -26% | 60 · -11% | 85 · -13% | 110 · -17% | 114 · -20% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 72 · -18% | 102 · -12% | 156 · -6% | 223 · -3% | 71 · -25% |
| H6 | 26 · -34%* | 83 · -29% | 133 · -20% | 181 · -9% | 251 · -12% | 77 · +4% |
| D | 29 · -41%* | 85 · -21% | 137 · -12% | 193 · -16% | 256 · -8% | 72 · -7% |
| L | 30 · -55% | 88 · -18% | 137 · -10% | 199 · -14% | 259 · -9% | 66 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 52 · +25% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 71 · -19% | 91 · -27% | 103 · -20% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.126 (n=151) | +0.011 (n=179) | -0.017 (n=180) | -0.023 (n=173) | -0.171 (n=35) | +0.000 (n=72) |
| spread · B | +0.079 (n=151) | +0.061 (n=181) | +0.028 (n=177) | +0.063 (n=175) | -0.241 (n=29) | +0.015 (n=67) |
| ml · A | -0.001 (n=149) | -0.003 (n=169) | -0.002 (n=175) | -0.001 (n=173) | -0.002 (n=36) | -0.004 (n=81) |
| ml · B | -0.004 (n=154) | -0.001 (n=191) | -0.001 (n=185) | -0.000 (n=170) | -0.002 (n=31) | -0.002 (n=85) |
| total · T | +0.990 (n=102) | +0.301 (n=133) | +0.109 (n=137) | +0.007 (n=137) | -0.087 (n=23) | +0.268 (n=71) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 294 | -0.086 (-0.29) | – | – | – |
| spread · A · D | 328 | -0.061 (-0.24) | – | – | – |
| spread · B · E | 294 | -0.138 (-0.52) | – | – | – |
| spread · B · D | 328 | -0.028 (-0.11) | – | – | – |
| ml · A · E | 294 | – | 0.2222 | 0.2119 | +0.0103 (2.55) |
| ml · A · D | 328 | – | 0.2220 | 0.2117 | +0.0104 (2.39) |
| ml · B · E | 294 | – | 0.2213 | 0.2119 | +0.0095 (2.00) |
| ml · B · D | 328 | – | 0.2209 | 0.2117 | +0.0092 (2.08) |
| total · T · E | 294 | +0.066 (0.21) | – | – | – |
| total · T · D | 328 | -0.341 (-1.27) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._