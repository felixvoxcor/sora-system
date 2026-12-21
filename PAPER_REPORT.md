# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **355** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · +1% | 106 · -5% | 162 · -7% | 240 · -13% | 277 · -9% | 39 · +3% |
| H6 | 61 · -13% | 113 · -11% | 194 · -4% | 276 · -7% | 308 · -7% | 47 · +1% |
| D | 70 · -7% | 122 · -11% | 195 · -4% | 265 · -5% | 318 · -5% | 37 · +3% |
| L | 79 · -23% | 135 · -13% | 188 · +0% | 268 · -1% | 305 · -3% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 38 · +32% | 52 · +26% | 68 · +10% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 77 · -6% | 91 · -6% | 92 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -11% | 106 · -6% | 163 · -3% | 237 · -8% | 275 · -4% | 41 · -21% |
| H6 | 86 · +1% | 131 · -3% | 196 · -5% | 273 · -7% | 313 · -8% | 42 · -17% |
| D | 82 · +5% | 134 · -1% | 193 · -2% | 279 · -6% | 326 · -7% | 29 · -21%* |
| L | 78 · -10% | 126 · +1% | 193 · -8% | 249 · -5% | 300 · -7% | 52 · -27% |
| D+conf | 10 · +16%* | 23 · -8%* | 31 · -1% | 52 · -4% | 63 · -3% | 5 · +14%* |
| D+fade | 34 · +12% | 49 · +4% | 74 · -5% | 98 · -13% | 103 · -15% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -18% | 106 · -10% | 160 · -15% | 234 · -8% | 274 · -11% | 41 · +5% |
| H6 | 70 · -23% | 124 · -8% | 183 · -11% | 273 · -8% | 312 · -5% | 43 · -3% |
| D | 71 · -18% | 128 · -15% | 189 · -11% | 273 · -7% | 317 · -5% | 38 · -17% |
| L | 86 · -25% | 133 · -18% | 191 · -7% | 270 · -4% | 309 · -4% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 40 · +33% | 60 · +20% | 72 · +24% | 11 · -44%* |
| D+fade | 47 · -29% | 66 · -26% | 86 · -30% | 113 · -30% | 116 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 67 · -13% | 106 · -17% | 163 · -12% | 240 · -10% | 272 · -12% | 43 · -9% |
| H6 | 84 · -17% | 141 · -13% | 204 · -9% | 282 · -9% | 318 · -8% | 37 · -19% |
| D | 81 · -2% | 131 · -3% | 199 · -2% | 285 · -6% | 318 · -8% | 37 · -5% |
| L | 83 · -1% | 124 · -10% | 187 · -9% | 261 · -9% | 305 · -11% | 46 · +7% |
| D+conf | 11 · +18%* | 18 · +3%* | 34 · -19% | 56 · -4% | 60 · +0% | 17 · -1%* |
| D+fade | 43 · -16% | 65 · -6% | 90 · -9% | 116 · -14% | 120 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 106 · -10% | 164 · -7% | 236 · -4% | 80 · -31% |
| H6 | 26 · -34%* | 88 · -28% | 140 · -20% | 193 · -11% | 270 · -13% | 85 · +6% |
| D | 29 · -41%* | 92 · -23% | 144 · -14% | 206 · -18% | 279 · -11% | 76 · -2% |
| L | 31 · -57% | 95 · -20% | 144 · -11% | 209 · -14% | 283 · -11% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 53 · -32% | 76 · -20% | 100 · -29% | 114 · -25% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.068 (n=162) | +0.010 (n=194) | +0.005 (n=195) | -0.005 (n=188) | -0.132 (n=38) | +0.013 (n=77) |
| spread · B | +0.061 (n=163) | +0.077 (n=196) | +0.026 (n=193) | +0.073 (n=193) | -0.355 (n=31) | +0.041 (n=74) |
| ml · A | -0.003 (n=160) | -0.003 (n=183) | -0.002 (n=189) | -0.000 (n=191) | -0.001 (n=40) | -0.004 (n=86) |
| ml · B | -0.006 (n=163) | -0.001 (n=204) | -0.001 (n=199) | -0.000 (n=187) | -0.005 (n=34) | -0.001 (n=90) |
| total · T | +0.915 (n=106) | +0.243 (n=140) | +0.090 (n=144) | +0.000 (n=144) | -0.087 (n=23) | +0.211 (n=76) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 316 | -0.030 (-0.11) | – | – | – |
| spread · A · D | 355 | +0.022 (0.09) | – | – | – |
| spread · B · E | 316 | -0.064 (-0.26) | – | – | – |
| spread · B · D | 355 | +0.034 (0.15) | – | – | – |
| ml · A · E | 315 | – | 0.2221 | 0.2127 | +0.0093 (2.37) |
| ml · A · D | 355 | – | 0.2235 | 0.2142 | +0.0092 (2.17) |
| ml · B · E | 315 | – | 0.2224 | 0.2127 | +0.0097 (2.11) |
| ml · B · D | 355 | – | 0.2237 | 0.2142 | +0.0095 (2.17) |
| total · T · E | 316 | -0.009 (-0.03) | – | – | – |
| total · T · D | 355 | -0.449 (-1.74) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._