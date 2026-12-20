# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **350** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 52 · +2% | 104 · -5% | 159 · -6% | 235 · -13% | 272 · -9% | 39 · +3% |
| H6 | 60 · -12% | 112 · -10% | 192 · -4% | 272 · -7% | 303 · -6% | 47 · +1% |
| D | 69 · -6% | 121 · -10% | 193 · -4% | 261 · -5% | 313 · -5% | 37 · +3% |
| L | 78 · -22% | 133 · -13% | 185 · -0% | 263 · -1% | 300 · -2% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 37 · +30% | 51 · +24% | 66 · +11% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 77 · -6% | 91 · -6% | 92 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -6% | 103 · -4% | 160 · -1% | 234 · -7% | 272 · -3% | 39 · -22% |
| H6 | 84 · +3% | 129 · -2% | 193 · -4% | 270 · -6% | 309 · -6% | 41 · -15% |
| D | 80 · +7% | 131 · +2% | 190 · -1% | 275 · -4% | 321 · -6% | 29 · -21%* |
| L | 75 · -6% | 123 · +3% | 190 · -6% | 246 · -3% | 296 · -6% | 51 · -29% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 51 · -2% | 62 · -1% | 5 · +14%* |
| D+fade | 34 · +12% | 49 · +4% | 74 · -5% | 98 · -13% | 103 · -15% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -16% | 104 · -8% | 157 · -13% | 230 · -7% | 270 · -10% | 40 · +8% |
| H6 | 70 · -23% | 123 · -8% | 181 · -10% | 270 · -7% | 307 · -3% | 43 · -3% |
| D | 71 · -18% | 127 · -14% | 187 · -10% | 269 · -5% | 313 · -4% | 37 · -15% |
| L | 85 · -24% | 131 · -17% | 188 · -6% | 265 · -3% | 304 · -2% | 42 · -1% |
| D+conf | 6 · +31%* | 23 · +47%* | 38 · +40% | 58 · +24% | 70 · +28% | 10 · -38%* |
| D+fade | 47 · -29% | 66 · -26% | 86 · -30% | 112 · -30% | 115 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · -9% | 103 · -14% | 160 · -10% | 236 · -9% | 267 · -11% | 43 · -9% |
| H6 | 82 · -15% | 139 · -12% | 201 · -8% | 279 · -8% | 313 · -7% | 37 · -19% |
| D | 79 · +1% | 129 · -1% | 196 · -1% | 281 · -5% | 314 · -7% | 36 · -6% |
| L | 80 · +3% | 121 · -8% | 184 · -7% | 258 · -8% | 302 · -10% | 44 · +9% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 53 · -1% | 57 · +4% | 17 · -1%* |
| D+fade | 43 · -16% | 65 · -6% | 90 · -9% | 116 · -14% | 120 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 105 · -11% | 162 · -7% | 232 · -4% | 79 · -30% |
| H6 | 26 · -34%* | 88 · -28% | 140 · -20% | 192 · -11% | 266 · -13% | 84 · +5% |
| D | 29 · -41%* | 91 · -22% | 143 · -13% | 204 · -18% | 274 · -11% | 76 · -2% |
| L | 31 · -57% | 94 · -19% | 143 · -11% | 207 · -14% | 278 · -11% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 53 · +23% | 26 · +17%* |
| D+fade | 20 · -43%* | 52 · -30% | 75 · -19% | 98 · -28% | 112 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.069 (n=159) | +0.000 (n=192) | -0.005 (n=193) | -0.005 (n=185) | -0.108 (n=37) | +0.013 (n=77) |
| spread · B | +0.062 (n=160) | +0.088 (n=193) | +0.037 (n=190) | +0.074 (n=190) | -0.200 (n=30) | +0.041 (n=74) |
| ml · A | -0.002 (n=157) | -0.003 (n=181) | -0.002 (n=187) | -0.000 (n=188) | -0.001 (n=38) | -0.004 (n=86) |
| ml · B | -0.005 (n=160) | -0.000 (n=201) | -0.001 (n=196) | -0.000 (n=184) | -0.002 (n=32) | -0.001 (n=90) |
| total · T | +0.914 (n=105) | +0.243 (n=140) | +0.084 (n=143) | -0.007 (n=143) | -0.087 (n=23) | +0.200 (n=75) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 311 | -0.017 (-0.06) | – | – | – |
| spread · A · D | 350 | +0.026 (0.11) | – | – | – |
| spread · B · E | 311 | -0.034 (-0.14) | – | – | – |
| spread · B · D | 350 | +0.061 (0.26) | – | – | – |
| ml · A · E | 310 | – | 0.2232 | 0.2145 | +0.0087 (2.18) |
| ml · A · D | 350 | – | 0.2245 | 0.2157 | +0.0088 (2.04) |
| ml · B · E | 310 | – | 0.2231 | 0.2145 | +0.0086 (1.86) |
| ml · B · D | 350 | – | 0.2243 | 0.2157 | +0.0086 (1.96) |
| total · T · E | 311 | +0.002 (0.01) | – | – | – |
| total · T · D | 350 | -0.450 (-1.73) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._