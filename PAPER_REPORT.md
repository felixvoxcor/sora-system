# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **399** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 117 · -6% | 181 · -5% | 270 · -10% | 311 · -6% | 42 · -5% |
| H6 | 68 · -16% | 127 · -10% | 217 · -4% | 311 · -5% | 348 · -5% | 51 · -3% |
| D | 78 · -10% | 137 · -10% | 221 · -3% | 301 · -4% | 359 · -4% | 40 · -0% |
| L | 88 · -22% | 151 · -10% | 210 · +2% | 300 · -1% | 344 · -2% | 52 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 14 · +10%* |
| D+fade | 45 · -24% | 65 · -15% | 91 · -8% | 108 · -9% | 109 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 79 · -11% | 121 · -5% | 185 · -2% | 268 · -7% | 309 · -3% | 44 · -26% |
| H6 | 100 · -2% | 152 · -5% | 224 · -5% | 311 · -5% | 356 · -6% | 43 · -15% |
| D | 95 · +2% | 153 · -3% | 220 · -4% | 316 · -5% | 367 · -6% | 32 · -17% |
| L | 89 · -8% | 146 · -2% | 221 · -9% | 285 · -5% | 339 · -6% | 57 · -27% |
| D+conf | 11 · +5%* | 25 · -16%* | 34 · -10% | 57 · -6% | 68 · -4% | 5 · +14%* |
| D+fade | 40 · -0% | 59 · -7% | 89 · -11% | 114 · -15% | 121 · -17% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 61 · -23% | 118 · -17% | 184 · -14% | 264 · -6% | 305 · -10% | 47 · -2% |
| H6 | 78 · -18% | 139 · -4% | 210 · -8% | 307 · -7% | 352 · -5% | 47 · +7% |
| D | 79 · -8% | 145 · -8% | 217 · -6% | 310 · -6% | 359 · -5% | 40 · -14% |
| L | 96 · -11% | 151 · -9% | 216 · -2% | 306 · -3% | 351 · -3% | 44 · -0% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 66 · +14% | 79 · +19% | 11 · -44%* |
| D+fade | 53 · -13% | 77 · -7% | 100 · -15% | 130 · -21% | 134 · -21% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 79 · -11% | 120 · -15% | 189 · -9% | 269 · -8% | 306 · -10% | 46 · -5% |
| H6 | 98 · -15% | 161 · -13% | 232 · -8% | 318 · -8% | 356 · -7% | 43 · -19% |
| D | 94 · -4% | 149 · -6% | 226 · -2% | 319 · -6% | 358 · -8% | 41 · +12% |
| L | 95 · -2% | 141 · -13% | 215 · -9% | 297 · -8% | 345 · -10% | 50 · +9% |
| D+conf | 13 · +9%* | 21 · -6%* | 39 · -18% | 63 · -3% | 68 · +2% | 17 · -1%* |
| D+fade | 50 · -12% | 75 · -5% | 105 · -6% | 132 · -11% | 137 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 176 · -5% | 260 · -1% | 93 · -20% |
| H6 | 26 · -34%* | 94 · -23% | 151 · -15% | 212 · -9% | 303 · -12% | 96 · +2% |
| D | 29 · -41%* | 102 · -14% | 159 · -9% | 227 · -15% | 307 · -9% | 92 · -13% |
| L | 32 · -58% | 104 · -12% | 161 · -8% | 231 · -12% | 314 · -10% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 29 · +18%* |
| D+fade | 20 · -43%* | 61 · -19% | 86 · -11% | 113 · -21% | 127 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.094 (n=181) | +0.028 (n=217) | +0.018 (n=221) | +0.000 (n=210) | -0.175 (n=40) | +0.022 (n=91) |
| spread · B | +0.054 (n=185) | +0.116 (n=224) | +0.032 (n=220) | +0.086 (n=221) | -0.353 (n=34) | +0.045 (n=89) |
| ml · A | -0.002 (n=184) | -0.003 (n=210) | -0.001 (n=217) | +0.000 (n=216) | -0.002 (n=42) | -0.003 (n=100) |
| ml · B | -0.005 (n=189) | -0.001 (n=232) | -0.001 (n=226) | +0.000 (n=215) | -0.004 (n=39) | -0.001 (n=105) |
| total · T | +0.973 (n=110) | +0.225 (n=151) | +0.088 (n=159) | +0.031 (n=161) | +0.038 (n=26) | +0.174 (n=86) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 353 | +0.016 (0.06) | – | – | – |
| spread · A · D | 399 | +0.081 (0.36) | – | – | – |
| spread · B · E | 353 | -0.017 (-0.07) | – | – | – |
| spread · B · D | 399 | -0.029 (-0.13) | – | – | – |
| ml · A · E | 352 | – | 0.2238 | 0.2139 | +0.0098 (2.62) |
| ml · A · D | 399 | – | 0.2248 | 0.2152 | +0.0096 (2.33) |
| ml · B · E | 352 | – | 0.2229 | 0.2139 | +0.0090 (2.01) |
| ml · B · D | 399 | – | 0.2241 | 0.2152 | +0.0089 (2.14) |
| total · T · E | 353 | +0.075 (0.25) | – | – | – |
| total · T · D | 399 | -0.412 (-1.64) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._