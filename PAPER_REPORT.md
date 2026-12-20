# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **344** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · +1% | 103 · -6% | 158 · -7% | 232 · -13% | 269 · -8% | 39 · +3% |
| H6 | 59 · -13% | 110 · -12% | 189 · -4% | 268 · -7% | 299 · -6% | 45 · -3% |
| D | 67 · -9% | 119 · -12% | 190 · -5% | 256 · -5% | 307 · -5% | 37 · +3% |
| L | 76 · -25% | 131 · -14% | 183 · -1% | 258 · -2% | 295 · -3% | 46 · -17% |
| D+conf | 8 · +19%* | 19 · +21%* | 37 · +30% | 51 · +24% | 66 · +11% | 13 · +4%* |
| D+fade | 37 · -23% | 55 · -17% | 76 · -8% | 90 · -7% | 91 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · -8% | 102 · -5% | 158 · -1% | 232 · -7% | 269 · -4% | 39 · -22% |
| H6 | 82 · +4% | 127 · -2% | 189 · -3% | 266 · -5% | 304 · -6% | 40 · -18% |
| D | 79 · +6% | 129 · +0% | 187 · -1% | 270 · -5% | 315 · -6% | 29 · -21%* |
| L | 73 · -9% | 121 · +2% | 187 · -7% | 243 · -4% | 291 · -6% | 50 · -28% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 51 · -2% | 62 · -1% | 5 · +14%* |
| D+fade | 33 · +9% | 48 · +3% | 73 · -7% | 97 · -14% | 102 · -16% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · -19% | 103 · -9% | 156 · -14% | 228 · -7% | 268 · -10% | 39 · +10% |
| H6 | 69 · -26% | 121 · -11% | 179 · -13% | 266 · -8% | 302 · -4% | 42 · -7% |
| D | 69 · -25% | 125 · -18% | 185 · -12% | 265 · -7% | 308 · -5% | 36 · -20% |
| L | 83 · -30% | 128 · -21% | 185 · -9% | 262 · -5% | 300 · -4% | 40 · -3% |
| D+conf | 6 · +31%* | 23 · +47%* | 38 · +40% | 58 · +24% | 70 · +28% | 10 · -38%* |
| D+fade | 46 · -35% | 65 · -30% | 85 · -33% | 111 · -32% | 114 · -31% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -11% | 102 · -16% | 158 · -10% | 233 · -10% | 264 · -11% | 43 · -9% |
| H6 | 81 · -17% | 136 · -13% | 197 · -8% | 275 · -8% | 307 · -8% | 37 · -19% |
| D | 77 · -3% | 127 · -3% | 193 · -2% | 277 · -6% | 309 · -8% | 35 · -4% |
| L | 78 · -1% | 119 · -11% | 181 · -8% | 255 · -8% | 299 · -10% | 41 · +17% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 53 · -1% | 57 · +4% | 17 · -1%* |
| D+fade | 42 · -22% | 64 · -9% | 89 · -12% | 115 · -16% | 119 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 73 · -19% | 104 · -12% | 160 · -7% | 230 · -4% | 78 · -29% |
| H6 | 26 · -34%* | 86 · -29% | 137 · -19% | 188 · -10% | 260 · -12% | 84 · +5% |
| D | 29 · -41%* | 88 · -22% | 140 · -13% | 199 · -17% | 268 · -10% | 76 · -2% |
| L | 31 · -57% | 91 · -18% | 140 · -10% | 204 · -14% | 272 · -10% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 53 · +23% | 26 · +17%* |
| D+fade | 20 · -43%* | 51 · -33% | 74 · -20% | 96 · -28% | 110 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.095 (n=158) | +0.005 (n=189) | -0.016 (n=190) | -0.011 (n=183) | -0.108 (n=37) | +0.000 (n=76) |
| spread · B | +0.082 (n=158) | +0.095 (n=189) | +0.032 (n=187) | +0.070 (n=187) | -0.200 (n=30) | +0.027 (n=73) |
| ml · A | -0.001 (n=156) | -0.003 (n=179) | -0.002 (n=185) | -0.000 (n=185) | -0.001 (n=38) | -0.004 (n=85) |
| ml · B | -0.005 (n=158) | -0.000 (n=197) | -0.001 (n=193) | -0.000 (n=181) | -0.002 (n=32) | -0.002 (n=89) |
| total · T | +0.923 (n=104) | +0.255 (n=137) | +0.071 (n=140) | -0.007 (n=140) | -0.087 (n=23) | +0.189 (n=74) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 308 | -0.025 (-0.09) | – | – | – |
| spread · A · D | 344 | -0.028 (-0.11) | – | – | – |
| spread · B · E | 308 | -0.044 (-0.17) | – | – | – |
| spread · B · D | 344 | +0.039 (0.16) | – | – | – |
| ml · A · E | 307 | – | 0.2238 | 0.2147 | +0.0091 (2.27) |
| ml · A · D | 344 | – | 0.2243 | 0.2140 | +0.0102 (2.39) |
| ml · B · E | 307 | – | 0.2239 | 0.2147 | +0.0092 (1.99) |
| ml · B · D | 344 | – | 0.2235 | 0.2140 | +0.0094 (2.14) |
| total · T · E | 308 | +0.003 (0.01) | – | – | – |
| total · T · D | 344 | -0.408 (-1.54) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._