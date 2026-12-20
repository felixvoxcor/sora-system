# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **346** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · +1% | 103 · -6% | 158 · -7% | 234 · -14% | 271 · -9% | 39 · +3% |
| H6 | 59 · -13% | 110 · -12% | 190 · -5% | 270 · -8% | 301 · -7% | 45 · -3% |
| D | 67 · -9% | 119 · -12% | 191 · -5% | 258 · -6% | 309 · -6% | 37 · +3% |
| L | 76 · -25% | 131 · -14% | 183 · -1% | 259 · -2% | 296 · -3% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 37 · +30% | 51 · +24% | 66 · +11% | 13 · +4%* |
| D+fade | 37 · -23% | 55 · -17% | 76 · -8% | 90 · -7% | 91 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · -8% | 102 · -5% | 159 · -2% | 233 · -7% | 271 · -4% | 39 · -22% |
| H6 | 83 · +2% | 128 · -2% | 190 · -3% | 267 · -5% | 306 · -6% | 40 · -18% |
| D | 79 · +6% | 129 · +0% | 188 · -2% | 271 · -5% | 317 · -6% | 29 · -21%* |
| L | 73 · -9% | 121 · +2% | 187 · -7% | 243 · -4% | 292 · -7% | 51 · -29% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 51 · -2% | 62 · -1% | 5 · +14%* |
| D+fade | 33 · +9% | 48 · +3% | 73 · -7% | 97 · -14% | 102 · -16% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · -19% | 103 · -9% | 156 · -14% | 229 · -7% | 269 · -10% | 40 · +8% |
| H6 | 69 · -26% | 121 · -11% | 179 · -13% | 268 · -9% | 304 · -5% | 42 · -7% |
| D | 69 · -25% | 125 · -18% | 185 · -12% | 266 · -7% | 310 · -6% | 36 · -20% |
| L | 83 · -30% | 128 · -21% | 185 · -9% | 262 · -5% | 301 · -4% | 41 · -5% |
| D+conf | 6 · +31%* | 23 · +47%* | 38 · +40% | 58 · +24% | 70 · +28% | 10 · -38%* |
| D+fade | 46 · -35% | 65 · -30% | 85 · -33% | 111 · -32% | 114 · -31% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -11% | 102 · -16% | 159 · -11% | 235 · -10% | 266 · -11% | 43 · -9% |
| H6 | 81 · -17% | 137 · -13% | 198 · -9% | 276 · -9% | 309 · -8% | 37 · -19% |
| D | 77 · -3% | 127 · -3% | 194 · -2% | 278 · -6% | 310 · -8% | 36 · -6% |
| L | 78 · -1% | 119 · -11% | 181 · -8% | 255 · -8% | 299 · -10% | 43 · +12% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 53 · -1% | 57 · +4% | 17 · -1%* |
| D+fade | 42 · -22% | 64 · -9% | 89 · -12% | 115 · -16% | 119 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 105 · -11% | 161 · -6% | 231 · -3% | 79 · -30% |
| H6 | 26 · -34%* | 87 · -28% | 138 · -19% | 190 · -10% | 262 · -12% | 84 · +5% |
| D | 29 · -41%* | 89 · -20% | 141 · -12% | 201 · -16% | 270 · -10% | 76 · -2% |
| L | 31 · -57% | 92 · -17% | 141 · -9% | 205 · -13% | 274 · -10% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 53 · +23% | 26 · +17%* |
| D+fade | 20 · -43%* | 52 · -30% | 75 · -19% | 98 · -28% | 112 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.095 (n=158) | +0.011 (n=190) | -0.010 (n=191) | -0.011 (n=183) | -0.108 (n=37) | +0.000 (n=76) |
| spread · B | +0.088 (n=159) | +0.100 (n=190) | +0.037 (n=188) | +0.070 (n=187) | -0.200 (n=30) | +0.027 (n=73) |
| ml · A | -0.001 (n=156) | -0.003 (n=179) | -0.002 (n=185) | -0.000 (n=185) | -0.001 (n=38) | -0.004 (n=85) |
| ml · B | -0.004 (n=159) | -0.000 (n=198) | -0.001 (n=194) | -0.000 (n=181) | -0.002 (n=32) | -0.002 (n=89) |
| total · T | +0.914 (n=105) | +0.254 (n=138) | +0.078 (n=141) | -0.007 (n=141) | -0.087 (n=23) | +0.200 (n=75) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 310 | -0.041 (-0.15) | – | – | – |
| spread · A · D | 346 | -0.045 (-0.19) | – | – | – |
| spread · B · E | 310 | -0.062 (-0.24) | – | – | – |
| spread · B · D | 346 | +0.023 (0.10) | – | – | – |
| ml · A · E | 309 | – | 0.2233 | 0.2142 | +0.0091 (2.29) |
| ml · A · D | 346 | – | 0.2239 | 0.2135 | +0.0103 (2.43) |
| ml · B · E | 309 | – | 0.2234 | 0.2142 | +0.0092 (2.00) |
| ml · B · D | 346 | – | 0.2230 | 0.2135 | +0.0095 (2.17) |
| total · T · E | 310 | +0.009 (0.03) | – | – | – |
| total · T · D | 346 | -0.410 (-1.56) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._