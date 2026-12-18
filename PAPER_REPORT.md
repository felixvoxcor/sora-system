# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **331** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · +1% | 100 · -7% | 153 · -9% | 223 · -15% | 259 · -11% | 37 · -2% |
| H6 | 56 · -12% | 105 · -13% | 182 · -6% | 258 · -9% | 287 · -9% | 44 · -5% |
| D | 64 · -11% | 115 · -12% | 183 · -5% | 247 · -7% | 295 · -6% | 36 · +0% |
| L | 72 · -26% | 125 · -16% | 176 · -3% | 248 · -2% | 283 · -4% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 36 · +34% | 50 · +27% | 64 · +14% | 12 · -4%* |
| D+fade | 35 · -24% | 53 · -18% | 73 · -9% | 86 · -10% | 87 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 62 · -11% | 99 · -6% | 153 · -1% | 227 · -8% | 261 · -4% | 35 · -24% |
| H6 | 78 · +2% | 123 · -3% | 183 · -4% | 257 · -5% | 293 · -6% | 38 · -24% |
| D | 74 · +6% | 124 · -0% | 180 · -1% | 259 · -5% | 303 · -6% | 28 · -18%* |
| L | 69 · -9% | 115 · +1% | 178 · -6% | 233 · -4% | 280 · -7% | 48 · -29% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 49 · -2% | 60 · -1% | 5 · +14%* |
| D+fade | 29 · +5%* | 44 · -1% | 68 · -8% | 91 · -17% | 96 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 52 · -21% | 99 · -9% | 151 · -14% | 219 · -12% | 258 · -14% | 38 · +9% |
| H6 | 66 · -25% | 115 · -12% | 172 · -13% | 258 · -8% | 291 · -6% | 40 · -11% |
| D | 66 · -28% | 121 · -18% | 178 · -12% | 256 · -7% | 296 · -7% | 35 · -27% |
| L | 80 · -33% | 121 · -24% | 176 · -10% | 252 · -6% | 289 · -6% | 38 · -7% |
| D+conf | 6 · +31%* | 23 · +47%* | 37 · +44% | 57 · +26% | 68 · +24% | 9 · -71%* |
| D+fade | 44 · -37% | 63 · -31% | 82 · -36% | 108 · -34% | 111 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 62 · -13% | 100 · -16% | 155 · -14% | 227 · -12% | 256 · -13% | 40 · -15% |
| H6 | 77 · -19% | 132 · -14% | 193 · -9% | 266 · -10% | 295 · -8% | 36 · -17% |
| D | 73 · -4% | 122 · -5% | 188 · -3% | 266 · -7% | 297 · -9% | 34 · -1% |
| L | 74 · -2% | 113 · -11% | 173 · -9% | 246 · -11% | 288 · -13% | 39 · +20% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 51 · -8% | 55 · -2% | 17 · -1%* |
| D+fade | 39 · -28% | 61 · -13% | 86 · -14% | 111 · -18% | 115 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 72 · -18% | 102 · -12% | 156 · -6% | 223 · -3% | 73 · -27% |
| H6 | 26 · -34%* | 83 · -29% | 134 · -19% | 183 · -9% | 253 · -12% | 78 · +3% |
| D | 29 · -41%* | 85 · -21% | 137 · -12% | 196 · -16% | 259 · -9% | 72 · -7% |
| L | 30 · -55% | 88 · -18% | 137 · -10% | 200 · -13% | 262 · -9% | 66 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 52 · +25% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 71 · -19% | 93 · -28% | 105 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 134. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.137 (n=153) | +0.027 (n=182) | -0.005 (n=183) | -0.011 (n=176) | -0.139 (n=36) | +0.014 (n=73) |
| spread · B | +0.092 (n=153) | +0.071 (n=183) | +0.039 (n=180) | +0.073 (n=178) | -0.200 (n=30) | +0.029 (n=68) |
| ml · A | -0.001 (n=151) | -0.003 (n=172) | -0.002 (n=178) | -0.001 (n=176) | -0.001 (n=37) | -0.004 (n=82) |
| ml · B | -0.005 (n=155) | -0.001 (n=193) | -0.001 (n=188) | -0.000 (n=173) | -0.002 (n=32) | -0.002 (n=86) |
| total · T | +0.990 (n=102) | +0.306 (n=134) | +0.109 (n=137) | +0.007 (n=137) | -0.087 (n=23) | +0.268 (n=71) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 296 | -0.035 (-0.12) | – | – | – |
| spread · A · D | 331 | -0.032 (-0.13) | – | – | – |
| spread · B · E | 296 | -0.113 (-0.43) | – | – | – |
| spread · B · D | 331 | -0.002 (-0.01) | – | – | – |
| ml · A · E | 296 | – | 0.2225 | 0.2124 | +0.0101 (2.47) |
| ml · A · D | 331 | – | 0.2226 | 0.2117 | +0.0109 (2.51) |
| ml · B · E | 296 | – | 0.2222 | 0.2124 | +0.0099 (2.08) |
| ml · B · D | 331 | – | 0.2215 | 0.2117 | +0.0098 (2.19) |
| total · T · E | 296 | +0.065 (0.21) | – | – | – |
| total · T · D | 331 | -0.330 (-1.23) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._