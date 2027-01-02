# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **445** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 70 · +1% | 137 · -4% | 203 · -4% | 299 · -8% | 345 · -5% | 48 · -1% |
| H6 | 84 · -12% | 147 · -8% | 243 · -2% | 348 · -5% | 392 · -4% | 53 · -3% |
| D | 92 · -9% | 157 · -9% | 249 · -3% | 337 · -5% | 400 · -5% | 45 · +6% |
| L | 102 · -20% | 172 · -10% | 238 · +1% | 334 · -2% | 384 · -2% | 58 · -14% |
| D+conf | 11 · +22%* | 23 · +25%* | 47 · +31% | 66 · +19% | 85 · +9% | 16 · +20%* |
| D+fade | 50 · -20% | 73 · -12% | 103 · -4% | 121 · -4% | 122 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 93 · -10% | 137 · -7% | 206 · -3% | 301 · -7% | 346 · -2% | 47 · -23% |
| H6 | 113 · -5% | 174 · -6% | 252 · -5% | 349 · -5% | 398 · -6% | 47 · -22% |
| D | 109 · +2% | 173 · -3% | 246 · -4% | 350 · -6% | 407 · -6% | 38 · -5% |
| L | 97 · -10% | 162 · -3% | 247 · -10% | 316 · -6% | 375 · -8% | 67 · -15% |
| D+conf | 15 · +3%* | 29 · -14%* | 41 · -7% | 66 · -4% | 79 · -3% | 6 · +27%* |
| D+fade | 45 · -3% | 67 · -7% | 98 · -11% | 124 · -14% | 132 · -17% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 73 · -13% | 133 · -14% | 207 · -12% | 290 · -4% | 338 · -7% | 54 · -11% |
| H6 | 96 · -15% | 161 · -6% | 236 · -7% | 342 · -7% | 395 · -6% | 50 · +4% |
| D | 95 · -9% | 168 · -8% | 244 · -8% | 346 · -7% | 398 · -7% | 47 · -5% |
| L | 113 · -11% | 175 · -10% | 243 · -4% | 341 · -5% | 388 · -5% | 53 · -10% |
| D+conf | 9 · +57%* | 29 · +39%* | 47 · +27% | 74 · +15% | 88 · +19% | 16 · -11%* |
| D+fade | 57 · -16% | 86 · -7% | 111 · -16% | 145 · -21% | 149 · -21% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 90 · -6% | 136 · -13% | 211 · -10% | 300 · -10% | 340 · -11% | 52 · -8% |
| H6 | 114 · -20% | 183 · -15% | 260 · -10% | 355 · -10% | 400 · -9% | 45 · -16% |
| D | 108 · -7% | 166 · -8% | 253 · -5% | 354 · -8% | 399 · -10% | 46 · +12% |
| L | 103 · -6% | 158 · -19% | 238 · -13% | 329 · -12% | 383 · -13% | 58 · +17% |
| D+conf | 18 · +25%* | 26 · +8%* | 48 · -10% | 72 · +1% | 81 · +6% | 17 · -1%* |
| D+fade | 54 · -18% | 81 · -10% | 113 · -9% | 142 · -14% | 148 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 125 · -15% | 197 · -9% | 287 · -4% | 106 · -15% |
| H6 | 33 · -37% | 107 · -25% | 167 · -18% | 239 · -12% | 337 · -13% | 108 · -1% |
| D | 35 · -34% | 114 · -18% | 177 · -11% | 257 · -16% | 344 · -10% | 101 · -9% |
| L | 38 · -50% | 116 · -14% | 180 · -9% | 262 · -13% | 353 · -10% | 89 · -12% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 47 · +6% | 65 · +12% | 31 · +17% |
| D+fade | 24 · -45%* | 70 · -26% | 96 · -18% | 126 · -24% | 141 · -20% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.094 (n=203) | +0.049 (n=243) | +0.020 (n=249) | -0.013 (n=238) | -0.170 (n=47) | +0.039 (n=103) |
| spread · B | +0.019 (n=206) | +0.087 (n=252) | +0.020 (n=246) | +0.069 (n=247) | -0.268 (n=41) | +0.041 (n=98) |
| ml · A | -0.002 (n=207) | -0.002 (n=236) | -0.001 (n=244) | -0.000 (n=243) | -0.001 (n=47) | -0.003 (n=111) |
| ml · B | -0.005 (n=211) | -0.001 (n=260) | -0.002 (n=253) | -0.000 (n=238) | -0.005 (n=48) | -0.001 (n=113) |
| total · T | +0.848 (n=125) | +0.251 (n=167) | +0.096 (n=177) | +0.039 (n=180) | +0.069 (n=29) | +0.156 (n=96) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 393 | +0.149 (0.62) | – | – | – |
| spread · A · D | 445 | +0.143 (0.71) | – | – | – |
| spread · B · E | 393 | -0.015 (-0.07) | – | – | – |
| spread · B · D | 445 | -0.046 (-0.22) | – | – | – |
| ml · A · E | 392 | – | 0.2178 | 0.2094 | +0.0084 (2.24) |
| ml · A · D | 445 | – | 0.2187 | 0.2094 | +0.0093 (2.34) |
| ml · B · E | 392 | – | 0.2194 | 0.2094 | +0.0100 (2.37) |
| ml · B · D | 445 | – | 0.2193 | 0.2094 | +0.0099 (2.54) |
| total · T · E | 393 | +0.009 (0.03) | – | – | – |
| total · T · D | 445 | -0.345 (-1.47) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._