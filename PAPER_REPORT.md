# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **337** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 50 · +3% | 101 · -6% | 155 · -8% | 227 · -13% | 263 · -9% | 39 · +3% |
| H6 | 57 · -10% | 107 · -11% | 185 · -4% | 263 · -7% | 293 · -7% | 44 · -5% |
| D | 66 · -8% | 117 · -11% | 186 · -4% | 252 · -5% | 301 · -5% | 36 · +0% |
| L | 74 · -23% | 128 · -14% | 180 · -1% | 253 · -1% | 289 · -2% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 36 · +34% | 50 · +27% | 64 · +14% | 12 · -4%* |
| D+fade | 36 · -21% | 54 · -16% | 75 · -6% | 89 · -6% | 90 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -9% | 101 · -6% | 156 · -2% | 230 · -8% | 265 · -4% | 37 · -22% |
| H6 | 80 · +4% | 125 · -2% | 186 · -3% | 262 · -5% | 298 · -6% | 39 · -21% |
| D | 77 · +6% | 127 · +0% | 184 · -1% | 264 · -5% | 309 · -6% | 28 · -18%* |
| L | 72 · -8% | 119 · +2% | 183 · -6% | 239 · -3% | 286 · -6% | 48 · -29% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 49 · -2% | 60 · -1% | 5 · +14%* |
| D+fade | 32 · +7% | 47 · +1% | 71 · -7% | 95 · -14% | 100 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · -19% | 101 · -8% | 153 · -13% | 223 · -9% | 263 · -12% | 39 · +10% |
| H6 | 67 · -23% | 118 · -9% | 175 · -11% | 262 · -7% | 297 · -5% | 40 · -11% |
| D | 68 · -24% | 123 · -16% | 181 · -10% | 260 · -5% | 302 · -5% | 35 · -27% |
| L | 82 · -29% | 124 · -19% | 180 · -7% | 257 · -3% | 294 · -4% | 39 · -9% |
| D+conf | 6 · +31%* | 23 · +47%* | 37 · +44% | 57 · +26% | 68 · +24% | 9 · -71%* |
| D+fade | 45 · -33% | 64 · -29% | 84 · -32% | 110 · -31% | 113 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -11% | 102 · -16% | 157 · -14% | 232 · -12% | 261 · -13% | 41 · -14% |
| H6 | 79 · -18% | 134 · -13% | 195 · -9% | 271 · -10% | 301 · -8% | 36 · -17% |
| D | 76 · -2% | 125 · -3% | 191 · -2% | 271 · -6% | 303 · -9% | 34 · -1% |
| L | 77 · +0% | 117 · -9% | 177 · -7% | 250 · -10% | 294 · -11% | 39 · +20% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 51 · -8% | 55 · -2% | 17 · -1%* |
| D+fade | 42 · -22% | 64 · -9% | 89 · -12% | 115 · -16% | 119 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 73 · -19% | 103 · -13% | 158 · -7% | 226 · -4% | 76 · -27% |
| H6 | 26 · -34%* | 85 · -30% | 136 · -20% | 185 · -10% | 256 · -12% | 81 · +4% |
| D | 29 · -41%* | 87 · -23% | 139 · -13% | 198 · -17% | 262 · -10% | 75 · -3% |
| L | 31 · -57% | 90 · -19% | 139 · -11% | 202 · -14% | 266 · -10% | 68 · -19% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 52 · +25% | 26 · +17%* |
| D+fade | 20 · -43%* | 50 · -35% | 73 · -22% | 95 · -30% | 107 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.103 (n=155) | +0.005 (n=185) | -0.011 (n=186) | -0.011 (n=180) | -0.139 (n=36) | +0.000 (n=75) |
| spread · B | +0.077 (n=156) | +0.081 (n=186) | +0.033 (n=184) | +0.071 (n=183) | -0.200 (n=30) | +0.014 (n=71) |
| ml · A | -0.001 (n=153) | -0.003 (n=175) | -0.002 (n=181) | -0.000 (n=180) | -0.001 (n=37) | -0.004 (n=84) |
| ml · B | -0.005 (n=157) | -0.001 (n=195) | -0.001 (n=191) | -0.000 (n=177) | -0.002 (n=32) | -0.002 (n=89) |
| total · T | +0.971 (n=103) | +0.279 (n=136) | +0.094 (n=139) | +0.007 (n=139) | -0.087 (n=23) | +0.233 (n=73) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 302 | -0.014 (-0.05) | – | – | – |
| spread · A · D | 337 | -0.007 (-0.03) | – | – | – |
| spread · B · E | 302 | -0.102 (-0.40) | – | – | – |
| spread · B · D | 337 | +0.011 (0.05) | – | – | – |
| ml · A · E | 302 | – | 0.2220 | 0.2130 | +0.0089 (2.20) |
| ml · A · D | 337 | – | 0.2221 | 0.2127 | +0.0094 (2.17) |
| ml · B · E | 302 | – | 0.2226 | 0.2130 | +0.0096 (2.05) |
| ml · B · D | 337 | – | 0.2220 | 0.2127 | +0.0093 (2.09) |
| total · T · E | 302 | -0.002 (-0.01) | – | – | – |
| total · T · D | 337 | -0.405 (-1.52) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._