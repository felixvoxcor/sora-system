# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **398** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 117 · -6% | 181 · -5% | 269 · -10% | 310 · -6% | 42 · -5% |
| H6 | 67 · -18% | 126 · -11% | 216 · -4% | 310 · -5% | 347 · -5% | 51 · -3% |
| D | 77 · -11% | 136 · -10% | 220 · -4% | 300 · -5% | 358 · -5% | 40 · -0% |
| L | 87 · -24% | 150 · -11% | 209 · +1% | 299 · -1% | 343 · -2% | 52 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 14 · +10%* |
| D+fade | 44 · -26% | 64 · -17% | 90 · -10% | 107 · -10% | 108 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 78 · -10% | 120 · -5% | 184 · -2% | 267 · -6% | 308 · -2% | 44 · -26% |
| H6 | 99 · -1% | 151 · -5% | 223 · -5% | 310 · -5% | 355 · -6% | 43 · -15% |
| D | 95 · +2% | 152 · -2% | 219 · -3% | 315 · -5% | 366 · -6% | 32 · -17% |
| L | 89 · -8% | 145 · -2% | 220 · -9% | 284 · -4% | 338 · -6% | 57 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 40 · -0% | 59 · -7% | 89 · -11% | 114 · -15% | 121 · -17% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 61 · -23% | 118 · -17% | 184 · -14% | 263 · -7% | 304 · -10% | 47 · -2% |
| H6 | 77 · -28% | 138 · -9% | 209 · -11% | 306 · -9% | 351 · -7% | 47 · +7% |
| D | 78 · -19% | 144 · -14% | 216 · -10% | 309 · -8% | 358 · -7% | 40 · -14% |
| L | 95 · -20% | 150 · -15% | 215 · -6% | 305 · -6% | 350 · -5% | 44 · -0% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 66 · +14% | 79 · +19% | 11 · -44%* |
| D+fade | 52 · -29% | 76 · -18% | 99 · -23% | 129 · -27% | 133 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 78 · -10% | 119 · -14% | 188 · -9% | 268 · -8% | 305 · -10% | 46 · -5% |
| H6 | 97 · -14% | 160 · -12% | 231 · -7% | 317 · -8% | 355 · -7% | 43 · -19% |
| D | 94 · -4% | 148 · -5% | 225 · -2% | 318 · -6% | 357 · -8% | 41 · +12% |
| L | 95 · -2% | 140 · -13% | 214 · -9% | 296 · -8% | 344 · -10% | 50 · +9% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 67 · +4% | 17 · -1%* |
| D+fade | 50 · -12% | 75 · -5% | 105 · -6% | 132 · -11% | 137 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 175 · -4% | 259 · -1% | 93 · -20% |
| H6 | 26 · -34%* | 93 · -24% | 150 · -16% | 211 · -10% | 302 · -13% | 96 · +2% |
| D | 29 · -41%* | 101 · -15% | 158 · -9% | 226 · -16% | 306 · -10% | 92 · -13% |
| L | 32 · -58% | 103 · -13% | 160 · -8% | 230 · -13% | 313 · -10% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 29 · +18%* |
| D+fade | 20 · -43%* | 60 · -20% | 85 · -12% | 112 · -22% | 126 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.094 (n=181) | +0.032 (n=216) | +0.018 (n=220) | +0.000 (n=209) | -0.175 (n=40) | +0.022 (n=90) |
| spread · B | +0.005 (n=184) | +0.112 (n=223) | +0.032 (n=219) | +0.086 (n=220) | -0.364 (n=33) | +0.045 (n=89) |
| ml · A | -0.002 (n=184) | -0.003 (n=209) | -0.001 (n=216) | +0.000 (n=215) | -0.002 (n=42) | -0.003 (n=99) |
| ml · B | -0.006 (n=188) | -0.001 (n=231) | -0.001 (n=225) | +0.000 (n=214) | -0.005 (n=38) | -0.001 (n=105) |
| total · T | +0.973 (n=110) | +0.233 (n=150) | +0.089 (n=158) | +0.031 (n=160) | +0.038 (n=26) | +0.176 (n=85) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 352 | -0.004 (-0.01) | – | – | – |
| spread · A · D | 398 | -0.018 (-0.08) | – | – | – |
| spread · B · E | 352 | +0.017 (0.07) | – | – | – |
| spread · B · D | 398 | -0.009 (-0.04) | – | – | – |
| ml · A · E | 351 | – | 0.2230 | 0.2130 | +0.0100 (2.65) |
| ml · A · D | 398 | – | 0.2241 | 0.2137 | +0.0104 (2.57) |
| ml · B · E | 351 | – | 0.2215 | 0.2130 | +0.0085 (1.90) |
| ml · B · D | 398 | – | 0.2225 | 0.2137 | +0.0088 (2.10) |
| total · T · E | 352 | +0.074 (0.25) | – | – | – |
| total · T · D | 398 | -0.417 (-1.66) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._