# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **348** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 52 · +2% | 104 · -5% | 159 · -6% | 235 · -13% | 272 · -9% | 39 · +3% |
| H6 | 60 · -12% | 111 · -11% | 191 · -4% | 271 · -7% | 302 · -7% | 46 · -1% |
| D | 68 · -8% | 120 · -11% | 192 · -5% | 259 · -6% | 311 · -5% | 37 · +3% |
| L | 77 · -24% | 132 · -14% | 184 · -1% | 261 · -1% | 298 · -3% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 37 · +30% | 51 · +24% | 66 · +11% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 77 · -6% | 91 · -6% | 92 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -6% | 103 · -4% | 160 · -1% | 234 · -7% | 272 · -3% | 39 · -22% |
| H6 | 84 · +3% | 129 · -2% | 192 · -3% | 269 · -5% | 308 · -6% | 40 · -18% |
| D | 80 · +7% | 131 · +2% | 190 · -1% | 273 · -4% | 319 · -6% | 29 · -21%* |
| L | 75 · -6% | 123 · +3% | 189 · -6% | 245 · -3% | 294 · -6% | 51 · -29% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 51 · -2% | 62 · -1% | 5 · +14%* |
| D+fade | 34 · +12% | 49 · +4% | 74 · -5% | 98 · -13% | 103 · -15% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -16% | 104 · -8% | 157 · -13% | 230 · -7% | 270 · -10% | 40 · +8% |
| H6 | 70 · -23% | 122 · -10% | 180 · -11% | 269 · -8% | 306 · -4% | 42 · -7% |
| D | 70 · -22% | 126 · -16% | 186 · -11% | 268 · -6% | 312 · -5% | 36 · -20% |
| L | 84 · -27% | 130 · -19% | 187 · -7% | 264 · -4% | 303 · -3% | 41 · -5% |
| D+conf | 6 · +31%* | 23 · +47%* | 38 · +40% | 58 · +24% | 70 · +28% | 10 · -38%* |
| D+fade | 47 · -29% | 66 · -26% | 86 · -30% | 112 · -30% | 115 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · -9% | 103 · -14% | 160 · -10% | 236 · -9% | 267 · -11% | 43 · -9% |
| H6 | 82 · -15% | 139 · -12% | 200 · -8% | 278 · -8% | 311 · -7% | 37 · -19% |
| D | 79 · +1% | 129 · -1% | 196 · -1% | 280 · -5% | 312 · -7% | 36 · -6% |
| L | 80 · +3% | 121 · -8% | 183 · -7% | 257 · -7% | 301 · -9% | 43 · +12% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 53 · -1% | 57 · +4% | 17 · -1%* |
| D+fade | 43 · -16% | 65 · -6% | 90 · -9% | 116 · -14% | 120 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 105 · -11% | 162 · -7% | 232 · -4% | 79 · -30% |
| H6 | 26 · -34%* | 87 · -28% | 139 · -19% | 191 · -10% | 264 · -13% | 84 · +5% |
| D | 29 · -41%* | 90 · -21% | 142 · -12% | 203 · -17% | 272 · -11% | 76 · -2% |
| L | 31 · -57% | 93 · -18% | 142 · -10% | 206 · -14% | 276 · -11% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 53 · +23% | 26 · +17%* |
| D+fade | 20 · -43%* | 52 · -30% | 75 · -19% | 98 · -28% | 112 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.069 (n=159) | +0.005 (n=191) | -0.005 (n=192) | -0.005 (n=184) | -0.108 (n=37) | +0.013 (n=77) |
| spread · B | +0.062 (n=160) | +0.083 (n=192) | +0.037 (n=190) | +0.074 (n=189) | -0.200 (n=30) | +0.041 (n=74) |
| ml · A | -0.002 (n=157) | -0.003 (n=180) | -0.002 (n=186) | -0.000 (n=187) | -0.001 (n=38) | -0.004 (n=86) |
| ml · B | -0.005 (n=160) | -0.001 (n=200) | -0.001 (n=196) | -0.000 (n=183) | -0.002 (n=32) | -0.001 (n=90) |
| total · T | +0.914 (n=105) | +0.245 (n=139) | +0.085 (n=142) | -0.007 (n=142) | -0.087 (n=23) | +0.200 (n=75) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 311 | -0.017 (-0.06) | – | – | – |
| spread · A · D | 348 | +0.006 (0.03) | – | – | – |
| spread · B · E | 311 | -0.034 (-0.14) | – | – | – |
| spread · B · D | 348 | +0.059 (0.25) | – | – | – |
| ml · A · E | 310 | – | 0.2232 | 0.2145 | +0.0087 (2.18) |
| ml · A · D | 348 | – | 0.2236 | 0.2143 | +0.0093 (2.15) |
| ml · B · E | 310 | – | 0.2231 | 0.2145 | +0.0086 (1.86) |
| ml · B · D | 348 | – | 0.2228 | 0.2143 | +0.0085 (1.93) |
| total · T · E | 311 | +0.002 (0.01) | – | – | – |
| total · T · D | 348 | -0.430 (-1.64) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._