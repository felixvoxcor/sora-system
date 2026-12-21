# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **354** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · +1% | 106 · -5% | 161 · -6% | 239 · -13% | 276 · -9% | 39 · +3% |
| H6 | 61 · -13% | 113 · -11% | 194 · -4% | 276 · -7% | 307 · -6% | 47 · +1% |
| D | 70 · -7% | 122 · -11% | 195 · -4% | 265 · -5% | 317 · -5% | 37 · +3% |
| L | 78 · -22% | 134 · -12% | 187 · +1% | 267 · -1% | 304 · -2% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 38 · +32% | 52 · +26% | 67 · +12% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 77 · -6% | 91 · -6% | 92 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 67 · -9% | 105 · -6% | 162 · -2% | 236 · -8% | 274 · -4% | 41 · -21% |
| H6 | 86 · +1% | 131 · -3% | 195 · -5% | 272 · -6% | 312 · -7% | 42 · -17% |
| D | 82 · +5% | 133 · +0% | 192 · -2% | 278 · -5% | 325 · -7% | 29 · -21%* |
| L | 77 · -9% | 125 · +2% | 192 · -7% | 248 · -4% | 299 · -6% | 52 · -27% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 51 · -2% | 62 · -1% | 5 · +14%* |
| D+fade | 34 · +12% | 49 · +4% | 74 · -5% | 98 · -13% | 103 · -15% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -18% | 106 · -10% | 159 · -15% | 233 · -8% | 273 · -11% | 41 · +5% |
| H6 | 70 · -23% | 124 · -8% | 183 · -11% | 273 · -8% | 311 · -5% | 43 · -3% |
| D | 71 · -18% | 128 · -15% | 189 · -11% | 273 · -7% | 317 · -5% | 37 · -15% |
| L | 85 · -24% | 132 · -17% | 190 · -7% | 269 · -4% | 308 · -4% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 40 · +33% | 60 · +20% | 72 · +24% | 10 · -38%* |
| D+fade | 47 · -29% | 66 · -26% | 86 · -30% | 113 · -30% | 116 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 66 · -12% | 105 · -16% | 162 · -11% | 239 · -10% | 271 · -12% | 43 · -9% |
| H6 | 84 · -17% | 141 · -13% | 203 · -9% | 281 · -9% | 317 · -8% | 37 · -19% |
| D | 81 · -2% | 131 · -3% | 198 · -2% | 284 · -6% | 317 · -8% | 37 · -5% |
| L | 82 · +0% | 123 · -10% | 186 · -8% | 260 · -8% | 304 · -10% | 46 · +7% |
| D+conf | 11 · +18%* | 18 · +3%* | 33 · -17% | 55 · -2% | 59 · +2% | 17 · -1%* |
| D+fade | 43 · -16% | 65 · -6% | 90 · -9% | 116 · -14% | 120 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 106 · -10% | 164 · -7% | 236 · -4% | 79 · -30% |
| H6 | 26 · -34%* | 88 · -28% | 140 · -20% | 193 · -11% | 269 · -13% | 85 · +6% |
| D | 29 · -41%* | 92 · -23% | 144 · -14% | 206 · -18% | 278 · -11% | 76 · -2% |
| L | 31 · -57% | 95 · -20% | 144 · -11% | 208 · -15% | 282 · -11% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 53 · -32% | 76 · -20% | 100 · -29% | 114 · -25% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.087 (n=161) | +0.010 (n=194) | +0.005 (n=195) | -0.005 (n=187) | -0.132 (n=38) | +0.013 (n=77) |
| spread · B | +0.080 (n=162) | +0.103 (n=195) | +0.052 (n=192) | +0.073 (n=192) | -0.200 (n=30) | +0.041 (n=74) |
| ml · A | -0.002 (n=159) | -0.003 (n=183) | -0.002 (n=189) | -0.000 (n=190) | -0.001 (n=40) | -0.004 (n=86) |
| ml · B | -0.005 (n=162) | -0.000 (n=203) | -0.001 (n=198) | -0.000 (n=186) | -0.001 (n=33) | -0.001 (n=90) |
| total · T | +0.915 (n=106) | +0.243 (n=140) | +0.090 (n=144) | +0.000 (n=144) | -0.087 (n=23) | +0.211 (n=76) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 315 | -0.023 (-0.08) | – | – | – |
| spread · A · D | 354 | +0.021 (0.09) | – | – | – |
| spread · B · E | 315 | -0.052 (-0.21) | – | – | – |
| spread · B · D | 354 | +0.041 (0.18) | – | – | – |
| ml · A · E | 314 | – | 0.2222 | 0.2130 | +0.0092 (2.33) |
| ml · A · D | 354 | – | 0.2236 | 0.2144 | +0.0092 (2.16) |
| ml · B · E | 314 | – | 0.2224 | 0.2130 | +0.0094 (2.04) |
| ml · B · D | 354 | – | 0.2237 | 0.2144 | +0.0093 (2.12) |
| total · T · E | 315 | -0.005 (-0.02) | – | – | – |
| total · T · D | 354 | -0.454 (-1.76) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._