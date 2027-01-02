# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **443** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 70 · +1% | 137 · -4% | 203 · -4% | 298 · -9% | 344 · -6% | 48 · -1% |
| H6 | 83 · -11% | 146 · -8% | 242 · -2% | 346 · -5% | 390 · -4% | 53 · -3% |
| D | 91 · -8% | 156 · -8% | 248 · -2% | 336 · -5% | 399 · -4% | 44 · +4% |
| L | 101 · -19% | 171 · -10% | 237 · +1% | 333 · -2% | 383 · -2% | 57 · -16% |
| D+conf | 11 · +22%* | 23 · +25%* | 47 · +31% | 66 · +19% | 85 · +9% | 15 · +15%* |
| D+fade | 50 · -20% | 73 · -12% | 103 · -4% | 121 · -4% | 122 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 92 · -11% | 136 · -7% | 205 · -3% | 300 · -8% | 345 · -3% | 47 · -23% |
| H6 | 112 · -4% | 172 · -6% | 250 · -5% | 347 · -5% | 396 · -6% | 47 · -22% |
| D | 109 · +2% | 172 · -3% | 244 · -4% | 348 · -6% | 405 · -6% | 38 · -5% |
| L | 97 · -10% | 162 · -3% | 245 · -10% | 314 · -6% | 373 · -8% | 67 · -15% |
| D+conf | 15 · +3%* | 29 · -14%* | 40 · -9% | 65 · -6% | 78 · -4% | 6 · +27%* |
| D+fade | 45 · -3% | 67 · -7% | 98 · -11% | 124 · -14% | 132 · -17% | 4 · -6%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 73 · -13% | 133 · -14% | 207 · -12% | 289 · -4% | 337 · -7% | 54 · -11% |
| H6 | 95 · -14% | 160 · -5% | 235 · -6% | 341 · -7% | 393 · -6% | 50 · +4% |
| D | 94 · -8% | 167 · -8% | 243 · -7% | 345 · -7% | 397 · -6% | 46 · -6% |
| L | 112 · -11% | 174 · -10% | 242 · -4% | 340 · -5% | 387 · -4% | 52 · -8% |
| D+conf | 9 · +57%* | 29 · +39%* | 47 · +27% | 74 · +15% | 88 · +19% | 15 · -14%* |
| D+fade | 57 · -16% | 86 · -7% | 111 · -16% | 145 · -21% | 149 · -21% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 89 · -7% | 135 · -13% | 210 · -11% | 299 · -10% | 339 · -11% | 52 · -8% |
| H6 | 113 · -19% | 181 · -15% | 258 · -10% | 353 · -10% | 398 · -9% | 45 · -16% |
| D | 108 · -7% | 166 · -8% | 251 · -5% | 352 · -8% | 397 · -9% | 46 · +12% |
| L | 103 · -6% | 158 · -19% | 236 · -13% | 327 · -12% | 381 · -13% | 58 · +17% |
| D+conf | 18 · +25%* | 26 · +8%* | 47 · -11% | 71 · +1% | 80 · +6% | 17 · -1%* |
| D+fade | 54 · -18% | 81 · -10% | 113 · -9% | 142 · -14% | 148 · -17% | 5 · +9%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 81 · -18% | 125 · -15% | 196 · -10% | 286 · -5% | 106 · -15% |
| H6 | 32 · -41% | 106 · -26% | 166 · -18% | 238 · -13% | 335 · -14% | 108 · -1% |
| D | 34 · -38% | 113 · -19% | 176 · -12% | 255 · -17% | 342 · -10% | 101 · -9% |
| L | 37 · -53% | 115 · -15% | 179 · -10% | 260 · -14% | 351 · -11% | 89 · -12% |
| D+conf | 3 · +28%* | 13 · +17%* | 29 · +5%* | 47 · +6% | 65 · +12% | 31 · +17% |
| D+fade | 24 · -45%* | 70 · -26% | 96 · -18% | 126 · -24% | 141 · -20% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.094 (n=203) | +0.041 (n=242) | +0.020 (n=248) | -0.013 (n=237) | -0.170 (n=47) | +0.039 (n=103) |
| spread · B | +0.015 (n=205) | +0.076 (n=250) | +0.020 (n=244) | +0.069 (n=245) | -0.275 (n=40) | +0.041 (n=98) |
| ml · A | -0.002 (n=207) | -0.002 (n=235) | -0.001 (n=243) | -0.000 (n=242) | -0.001 (n=47) | -0.003 (n=111) |
| ml · B | -0.005 (n=210) | -0.002 (n=258) | -0.002 (n=251) | -0.000 (n=236) | -0.005 (n=47) | -0.001 (n=113) |
| total · T | +0.848 (n=125) | +0.259 (n=166) | +0.097 (n=176) | +0.039 (n=179) | +0.069 (n=29) | +0.156 (n=96) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 392 | +0.146 (0.61) | – | – | – |
| spread · A · D | 443 | +0.144 (0.71) | – | – | – |
| spread · B · E | 392 | -0.027 (-0.12) | – | – | – |
| spread · B · D | 443 | -0.049 (-0.23) | – | – | – |
| ml · A · E | 391 | – | 0.2182 | 0.2098 | +0.0085 (2.25) |
| ml · A · D | 443 | – | 0.2187 | 0.2097 | +0.0090 (2.27) |
| ml · B · E | 391 | – | 0.2199 | 0.2098 | +0.0102 (2.42) |
| ml · B · D | 443 | – | 0.2195 | 0.2097 | +0.0098 (2.52) |
| total · T · E | 392 | +0.005 (0.02) | – | – | – |
| total · T · D | 443 | -0.375 (-1.59) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._