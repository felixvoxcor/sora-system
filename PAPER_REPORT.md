# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **390** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 115 · -4% | 178 · -5% | 264 · -10% | 305 · -7% | 42 · -5% |
| H6 | 65 · -16% | 124 · -10% | 212 · -4% | 304 · -6% | 339 · -6% | 51 · -3% |
| D | 75 · -8% | 133 · -10% | 215 · -4% | 294 · -5% | 350 · -6% | 40 · -0% |
| L | 85 · -22% | 147 · -11% | 204 · +1% | 294 · -1% | 336 · -3% | 51 · -21% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 14 · +10%* |
| D+fade | 42 · -23% | 61 · -16% | 86 · -10% | 103 · -10% | 104 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -9% | 119 · -4% | 182 · -0% | 262 · -7% | 303 · -2% | 44 · -26% |
| H6 | 98 · +0% | 149 · -3% | 220 · -4% | 304 · -6% | 348 · -6% | 42 · -17% |
| D | 94 · +3% | 150 · -1% | 215 · -3% | 309 · -6% | 360 · -6% | 30 · -24% |
| L | 88 · -7% | 143 · -0% | 217 · -7% | 277 · -4% | 330 · -5% | 57 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 39 · +2% | 57 · -4% | 85 · -11% | 110 · -16% | 117 · -17% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -21% | 116 · -16% | 181 · -14% | 258 · -7% | 299 · -11% | 47 · -2% |
| H6 | 75 · -26% | 135 · -8% | 205 · -11% | 300 · -10% | 344 · -8% | 46 · +3% |
| D | 76 · -17% | 141 · -13% | 211 · -11% | 303 · -9% | 351 · -8% | 39 · -19% |
| L | 92 · -21% | 146 · -16% | 210 · -7% | 299 · -7% | 342 · -7% | 44 · -0% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 78 · +19% | 11 · -44%* |
| D+fade | 50 · -26% | 73 · -17% | 95 · -24% | 125 · -27% | 129 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -8% | 118 · -13% | 184 · -8% | 263 · -8% | 300 · -10% | 46 · -5% |
| H6 | 96 · -13% | 157 · -12% | 227 · -7% | 311 · -8% | 349 · -7% | 41 · -15% |
| D | 93 · -3% | 146 · -4% | 221 · -1% | 313 · -6% | 351 · -8% | 39 · +3% |
| L | 94 · -1% | 138 · -11% | 210 · -8% | 289 · -7% | 337 · -10% | 49 · +11% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 49 · -10% | 73 · -2% | 101 · -5% | 128 · -11% | 133 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 173 · -5% | 256 · -1% | 91 · -20% |
| H6 | 26 · -34%* | 93 · -24% | 149 · -17% | 207 · -11% | 294 · -13% | 96 · +2% |
| D | 29 · -41%* | 99 · -17% | 156 · -11% | 223 · -17% | 300 · -10% | 90 · -11% |
| L | 32 · -58% | 101 · -15% | 158 · -10% | 226 · -14% | 306 · -11% | 81 · -18% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 29 · +18%* |
| D+fade | 20 · -43%* | 59 · -22% | 84 · -14% | 110 · -24% | 124 · -20% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.107 (n=178) | +0.033 (n=212) | +0.019 (n=215) | +0.000 (n=204) | -0.175 (n=40) | +0.012 (n=86) |
| spread · B | +0.016 (n=182) | +0.114 (n=220) | +0.028 (n=215) | +0.088 (n=217) | -0.364 (n=33) | +0.035 (n=85) |
| ml · A | -0.002 (n=181) | -0.003 (n=205) | -0.001 (n=211) | -0.000 (n=210) | -0.002 (n=42) | -0.003 (n=95) |
| ml · B | -0.006 (n=184) | -0.001 (n=227) | -0.001 (n=221) | +0.000 (n=210) | -0.005 (n=38) | -0.001 (n=101) |
| total · T | +0.973 (n=110) | +0.242 (n=149) | +0.090 (n=156) | +0.032 (n=158) | +0.038 (n=26) | +0.179 (n=84) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 347 | +0.011 (0.04) | – | – | – |
| spread · A · D | 390 | -0.016 (-0.07) | – | – | – |
| spread · B · E | 347 | +0.026 (0.11) | – | – | – |
| spread · B · D | 390 | -0.002 (-0.01) | – | – | – |
| ml · A · E | 346 | – | 0.2240 | 0.2139 | +0.0101 (2.65) |
| ml · A · D | 390 | – | 0.2242 | 0.2135 | +0.0108 (2.63) |
| ml · B · E | 346 | – | 0.2223 | 0.2139 | +0.0084 (1.88) |
| ml · B · D | 390 | – | 0.2223 | 0.2135 | +0.0089 (2.09) |
| total · T · E | 347 | +0.082 (0.28) | – | – | – |
| total · T · D | 390 | -0.424 (-1.67) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._