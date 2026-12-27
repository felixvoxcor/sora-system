# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **397** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 116 · -5% | 180 · -5% | 268 · -10% | 309 · -6% | 42 · -5% |
| H6 | 66 · -17% | 125 · -11% | 215 · -4% | 309 · -5% | 346 · -5% | 51 · -3% |
| D | 76 · -10% | 135 · -10% | 219 · -3% | 299 · -4% | 357 · -4% | 40 · -0% |
| L | 86 · -23% | 149 · -11% | 208 · +2% | 298 · -1% | 342 · -2% | 52 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 14 · +10%* |
| D+fade | 43 · -25% | 63 · -16% | 89 · -8% | 106 · -9% | 107 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 78 · -10% | 120 · -5% | 183 · -1% | 266 · -6% | 307 · -2% | 44 · -26% |
| H6 | 99 · -1% | 150 · -4% | 222 · -4% | 309 · -5% | 354 · -6% | 43 · -15% |
| D | 95 · +2% | 151 · -2% | 218 · -3% | 314 · -5% | 365 · -6% | 32 · -17% |
| L | 89 · -8% | 144 · -1% | 219 · -8% | 283 · -4% | 337 · -6% | 57 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 40 · -0% | 58 · -5% | 88 · -10% | 113 · -14% | 120 · -16% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -21% | 117 · -17% | 183 · -14% | 262 · -7% | 303 · -10% | 47 · -2% |
| H6 | 76 · -27% | 137 · -8% | 208 · -11% | 305 · -9% | 350 · -7% | 47 · +7% |
| D | 77 · -18% | 143 · -13% | 215 · -10% | 308 · -8% | 357 · -7% | 40 · -14% |
| L | 94 · -19% | 149 · -14% | 214 · -5% | 304 · -6% | 349 · -5% | 44 · -0% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 66 · +14% | 79 · +19% | 11 · -44%* |
| D+fade | 51 · -27% | 75 · -17% | 98 · -22% | 128 · -26% | 132 · -26% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 78 · -10% | 119 · -14% | 187 · -8% | 267 · -8% | 304 · -10% | 46 · -5% |
| H6 | 97 · -14% | 159 · -12% | 230 · -7% | 316 · -7% | 354 · -7% | 43 · -19% |
| D | 94 · -4% | 147 · -5% | 224 · -1% | 317 · -6% | 356 · -8% | 41 · +12% |
| L | 95 · -2% | 139 · -12% | 213 · -8% | 295 · -7% | 343 · -10% | 50 · +9% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 67 · +4% | 17 · -1%* |
| D+fade | 50 · -12% | 74 · -4% | 104 · -5% | 131 · -11% | 136 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 175 · -4% | 259 · -1% | 92 · -19% |
| H6 | 26 · -34%* | 93 · -24% | 150 · -16% | 211 · -10% | 301 · -13% | 96 · +2% |
| D | 29 · -41%* | 101 · -15% | 158 · -9% | 225 · -16% | 305 · -10% | 92 · -13% |
| L | 32 · -58% | 103 · -13% | 160 · -8% | 229 · -13% | 312 · -11% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 29 · +18%* |
| D+fade | 20 · -43%* | 60 · -20% | 85 · -12% | 111 · -23% | 125 · -19% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.100 (n=180) | +0.033 (n=215) | +0.018 (n=219) | +0.000 (n=208) | -0.175 (n=40) | +0.022 (n=89) |
| spread · B | +0.011 (n=183) | +0.113 (n=222) | +0.032 (n=218) | +0.087 (n=219) | -0.364 (n=33) | +0.045 (n=88) |
| ml · A | -0.002 (n=183) | -0.003 (n=208) | -0.001 (n=215) | +0.000 (n=214) | -0.002 (n=42) | -0.003 (n=98) |
| ml · B | -0.006 (n=187) | -0.001 (n=230) | -0.001 (n=224) | +0.000 (n=213) | -0.005 (n=38) | -0.001 (n=104) |
| total · T | +0.973 (n=110) | +0.233 (n=150) | +0.089 (n=158) | +0.031 (n=160) | +0.038 (n=26) | +0.176 (n=85) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 351 | +0.008 (0.03) | – | – | – |
| spread · A · D | 397 | -0.008 (-0.03) | – | – | – |
| spread · B · E | 351 | +0.022 (0.09) | – | – | – |
| spread · B · D | 397 | -0.002 (-0.01) | – | – | – |
| ml · A · E | 350 | – | 0.2233 | 0.2134 | +0.0098 (2.61) |
| ml · A · D | 397 | – | 0.2243 | 0.2141 | +0.0102 (2.53) |
| ml · B · E | 350 | – | 0.2218 | 0.2134 | +0.0084 (1.87) |
| ml · B · D | 397 | – | 0.2228 | 0.2141 | +0.0087 (2.07) |
| total · T · E | 351 | +0.075 (0.25) | – | – | – |
| total · T · D | 397 | -0.418 (-1.66) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._