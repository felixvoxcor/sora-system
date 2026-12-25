# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **387** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 56 · -2% | 114 · -3% | 176 · -4% | 261 · -10% | 302 · -7% | 42 · -5% |
| H6 | 64 · -14% | 123 · -9% | 210 · -3% | 302 · -5% | 337 · -6% | 50 · -5% |
| D | 74 · -7% | 132 · -9% | 213 · -3% | 292 · -5% | 348 · -5% | 39 · -2% |
| L | 84 · -21% | 146 · -10% | 203 · +1% | 292 · -1% | 334 · -2% | 50 · -24% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 13 · +4%* |
| D+fade | 41 · -21% | 60 · -15% | 85 · -9% | 102 · -9% | 103 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 76 · -8% | 118 · -3% | 179 · +0% | 259 · -6% | 300 · -2% | 44 · -26% |
| H6 | 97 · +1% | 148 · -3% | 218 · -4% | 301 · -6% | 345 · -6% | 42 · -17% |
| D | 93 · +5% | 148 · -1% | 213 · -3% | 307 · -6% | 357 · -7% | 30 · -24% |
| L | 87 · -6% | 142 · +0% | 216 · -7% | 275 · -4% | 328 · -5% | 56 · -26% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 38 · +5% | 56 · -2% | 84 · -10% | 109 · -15% | 116 · -17% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 59 · -20% | 114 · -14% | 179 · -13% | 255 · -7% | 296 · -11% | 47 · -2% |
| H6 | 74 · -25% | 134 · -8% | 203 · -10% | 298 · -9% | 342 · -8% | 45 · +0% |
| D | 75 · -16% | 140 · -12% | 209 · -10% | 301 · -9% | 349 · -8% | 38 · -17% |
| L | 91 · -20% | 145 · -15% | 209 · -6% | 297 · -6% | 340 · -6% | 43 · -4% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 78 · +19% | 11 · -44%* |
| D+fade | 49 · -24% | 72 · -16% | 94 · -23% | 124 · -27% | 128 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 76 · -7% | 117 · -12% | 181 · -8% | 260 · -8% | 297 · -10% | 46 · -5% |
| H6 | 95 · -12% | 156 · -11% | 225 · -7% | 308 · -8% | 346 · -8% | 41 · -15% |
| D | 92 · -2% | 145 · -3% | 219 · -2% | 311 · -6% | 348 · -9% | 39 · +3% |
| L | 93 · +0% | 137 · -11% | 209 · -7% | 287 · -7% | 335 · -10% | 48 · +10% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 48 · -8% | 72 · -1% | 100 · -4% | 127 · -10% | 132 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 172 · -6% | 255 · -1% | 89 · -21% |
| H6 | 26 · -34%* | 92 · -25% | 147 · -18% | 205 · -12% | 292 · -14% | 95 · +3% |
| D | 29 · -41%* | 98 · -18% | 154 · -12% | 221 · -18% | 298 · -11% | 89 · -12% |
| L | 32 · -58% | 99 · -17% | 156 · -11% | 224 · -15% | 304 · -12% | 80 · -19% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 28 · +16%* |
| D+fade | 20 · -43%* | 58 · -24% | 83 · -15% | 109 · -25% | 123 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.114 (n=176) | +0.014 (n=210) | +0.014 (n=213) | +0.000 (n=203) | -0.175 (n=40) | +0.012 (n=85) |
| spread · B | +0.045 (n=179) | +0.106 (n=218) | +0.023 (n=213) | +0.088 (n=216) | -0.364 (n=33) | +0.036 (n=84) |
| ml · A | -0.002 (n=179) | -0.003 (n=203) | -0.002 (n=209) | -0.000 (n=209) | -0.002 (n=42) | -0.003 (n=94) |
| ml · B | -0.006 (n=181) | -0.001 (n=225) | -0.001 (n=219) | +0.000 (n=209) | -0.005 (n=38) | -0.001 (n=100) |
| total · T | +0.973 (n=110) | +0.252 (n=147) | +0.097 (n=154) | +0.026 (n=156) | +0.038 (n=26) | +0.181 (n=83) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 344 | +0.039 (0.14) | – | – | – |
| spread · A · D | 387 | +0.015 (0.06) | – | – | – |
| spread · B · E | 344 | +0.073 (0.30) | – | – | – |
| spread · B · D | 387 | +0.021 (0.09) | – | – | – |
| ml · A · E | 343 | – | 0.2227 | 0.2132 | +0.0095 (2.51) |
| ml · A · D | 387 | – | 0.2231 | 0.2131 | +0.0100 (2.46) |
| ml · B · E | 343 | – | 0.2207 | 0.2132 | +0.0075 (1.69) |
| ml · B · D | 387 | – | 0.2216 | 0.2131 | +0.0085 (2.02) |
| total · T · E | 344 | +0.075 (0.25) | – | – | – |
| total · T · D | 387 | -0.446 (-1.75) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._