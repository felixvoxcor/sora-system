# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **357** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · +1% | 106 · -5% | 162 · -7% | 241 · -14% | 279 · -10% | 39 · +3% |
| H6 | 61 · -13% | 114 · -12% | 195 · -4% | 278 · -7% | 310 · -7% | 47 · +1% |
| D | 70 · -7% | 122 · -11% | 197 · -4% | 267 · -5% | 320 · -5% | 37 · +3% |
| L | 79 · -23% | 135 · -13% | 189 · -0% | 270 · -1% | 307 · -3% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 38 · +32% | 52 · +26% | 68 · +10% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 78 · -8% | 92 · -7% | 93 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 69 · -12% | 107 · -7% | 164 · -3% | 239 · -9% | 277 · -5% | 41 · -21% |
| H6 | 87 · -0% | 133 · -5% | 198 · -6% | 275 · -7% | 315 · -8% | 42 · -17% |
| D | 83 · +3% | 135 · -1% | 195 · -3% | 281 · -6% | 328 · -8% | 29 · -21%* |
| L | 78 · -10% | 128 · -1% | 195 · -9% | 251 · -5% | 302 · -7% | 52 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 32 · -4% | 53 · -6% | 64 · -4% | 5 · +14%* |
| D+fade | 34 · +12% | 49 · +4% | 75 · -7% | 99 · -14% | 104 · -16% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -18% | 106 · -10% | 160 · -15% | 235 · -9% | 275 · -12% | 42 · +6% |
| H6 | 70 · -23% | 125 · -9% | 184 · -12% | 275 · -9% | 314 · -6% | 43 · -3% |
| D | 71 · -18% | 128 · -15% | 191 · -11% | 275 · -7% | 319 · -6% | 38 · -17% |
| L | 86 · -25% | 133 · -18% | 193 · -8% | 272 · -5% | 311 · -5% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 40 · +33% | 60 · +20% | 72 · +24% | 11 · -44%* |
| D+fade | 47 · -29% | 66 · -26% | 87 · -31% | 114 · -31% | 117 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -13% | 107 · -16% | 164 · -11% | 241 · -10% | 274 · -12% | 43 · -9% |
| H6 | 85 · -16% | 143 · -13% | 206 · -10% | 284 · -9% | 320 · -8% | 37 · -19% |
| D | 82 · -2% | 132 · -2% | 201 · -3% | 287 · -6% | 320 · -8% | 37 · -5% |
| L | 83 · -1% | 125 · -11% | 189 · -9% | 263 · -9% | 307 · -11% | 46 · +7% |
| D+conf | 12 · +18%* | 19 · +4%* | 35 · -18% | 57 · -3% | 61 · +1% | 17 · -1%* |
| D+fade | 43 · -16% | 65 · -6% | 91 · -10% | 117 · -15% | 121 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 106 · -10% | 164 · -7% | 236 · -4% | 82 · -30% |
| H6 | 26 · -34%* | 88 · -28% | 140 · -20% | 194 · -11% | 271 · -13% | 86 · +4% |
| D | 29 · -41%* | 92 · -23% | 144 · -14% | 207 · -19% | 280 · -11% | 77 · -3% |
| L | 31 · -57% | 95 · -20% | 144 · -11% | 210 · -15% | 285 · -12% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 53 · -32% | 76 · -20% | 100 · -29% | 114 · -25% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.068 (n=162) | +0.010 (n=195) | +0.005 (n=197) | -0.011 (n=189) | -0.132 (n=38) | +0.000 (n=78) |
| spread · B | +0.073 (n=164) | +0.076 (n=198) | +0.015 (n=195) | +0.067 (n=195) | -0.375 (n=32) | +0.027 (n=75) |
| ml · A | -0.003 (n=160) | -0.003 (n=184) | -0.002 (n=191) | -0.000 (n=193) | -0.001 (n=40) | -0.004 (n=87) |
| ml · B | -0.005 (n=164) | -0.001 (n=206) | -0.001 (n=201) | -0.000 (n=189) | -0.006 (n=35) | -0.001 (n=91) |
| total · T | +0.915 (n=106) | +0.243 (n=140) | +0.090 (n=144) | +0.000 (n=144) | -0.087 (n=23) | +0.211 (n=76) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 318 | -0.031 (-0.11) | – | – | – |
| spread · A · D | 357 | +0.027 (0.12) | – | – | – |
| spread · B · E | 318 | -0.071 (-0.29) | – | – | – |
| spread · B · D | 357 | +0.025 (0.11) | – | – | – |
| ml · A · E | 317 | – | 0.2216 | 0.2122 | +0.0094 (2.39) |
| ml · A · D | 357 | – | 0.2230 | 0.2136 | +0.0095 (2.23) |
| ml · B · E | 317 | – | 0.2217 | 0.2122 | +0.0095 (2.07) |
| ml · B · D | 357 | – | 0.2231 | 0.2136 | +0.0095 (2.18) |
| total · T · E | 318 | -0.007 (-0.02) | – | – | – |
| total · T · D | 357 | -0.469 (-1.81) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._