# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **423** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · +1% | 129 · -4% | 193 · -4% | 284 · -9% | 329 · -6% | 48 · -1% |
| H6 | 76 · -13% | 136 · -9% | 228 · -2% | 329 · -5% | 371 · -4% | 52 · -1% |
| D | 85 · -6% | 147 · -8% | 235 · -1% | 320 · -3% | 381 · -3% | 42 · +4% |
| L | 95 · -18% | 162 · -10% | 224 · +3% | 317 · +0% | 366 · -0% | 54 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 60 · +19% | 79 · +7% | 14 · +10%* |
| D+fade | 49 · -19% | 71 · -12% | 100 · -3% | 118 · -4% | 119 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 88 · -9% | 131 · -5% | 198 · -2% | 288 · -7% | 332 · -2% | 45 · -28% |
| H6 | 106 · -2% | 162 · -5% | 238 · -4% | 330 · -5% | 377 · -5% | 46 · -20% |
| D | 101 · +2% | 163 · -3% | 233 · -4% | 334 · -5% | 387 · -5% | 36 · -10% |
| L | 93 · -8% | 155 · -2% | 236 · -9% | 302 · -5% | 357 · -6% | 63 · -19% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 43 · +2% | 65 · -4% | 95 · -8% | 121 · -12% | 128 · -14% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -21% | 126 · -18% | 195 · -14% | 277 · -6% | 323 · -8% | 53 · -9% |
| H6 | 86 · -19% | 148 · -5% | 222 · -7% | 324 · -6% | 374 · -6% | 49 · +6% |
| D | 86 · -9% | 157 · -7% | 231 · -6% | 329 · -5% | 381 · -5% | 42 · -11% |
| L | 104 · -12% | 163 · -9% | 230 · -2% | 324 · -3% | 371 · -3% | 48 · -8% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 70 · +10% | 84 · +14% | 13 · -30%* |
| D+fade | 56 · -14% | 84 · -5% | 108 · -13% | 140 · -19% | 144 · -19% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -12% | 130 · -16% | 203 · -12% | 287 · -10% | 327 · -12% | 49 · -7% |
| H6 | 104 · -19% | 171 · -15% | 247 · -10% | 336 · -9% | 379 · -8% | 44 · -17% |
| D | 100 · -10% | 157 · -10% | 238 · -5% | 336 · -7% | 379 · -9% | 44 · +17% |
| L | 99 · -4% | 151 · -17% | 227 · -11% | 313 · -10% | 365 · -12% | 54 · +15% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 52 · -15% | 79 · -8% | 111 · -7% | 139 · -12% | 145 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 80 · -19% | 119 · -13% | 189 · -8% | 277 · -4% | 100 · -18% |
| H6 | 31 · -39% | 103 · -24% | 161 · -16% | 227 · -10% | 322 · -12% | 101 · -2% |
| D | 33 · -36% | 109 · -16% | 169 · -10% | 241 · -14% | 326 · -9% | 97 · -12% |
| L | 36 · -52% | 112 · -13% | 172 · -7% | 247 · -12% | 335 · -9% | 85 · -15% |
| D+conf | 3 · +28%* | 12 · +27%* | 27 · +13%* | 44 · +13% | 62 · +17% | 30 · +14% |
| D+fade | 23 · -42%* | 67 · -23% | 93 · -16% | 122 · -22% | 137 · -18% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.073 (n=193) | +0.013 (n=228) | +0.021 (n=235) | -0.009 (n=224) | -0.167 (n=42) | +0.040 (n=100) |
| spread · B | +0.015 (n=198) | +0.088 (n=238) | +0.034 (n=233) | +0.072 (n=236) | -0.289 (n=38) | +0.042 (n=95) |
| ml · A | -0.003 (n=195) | -0.003 (n=222) | -0.001 (n=231) | -0.000 (n=230) | -0.002 (n=44) | -0.003 (n=108) |
| ml · B | -0.005 (n=203) | -0.001 (n=247) | -0.002 (n=238) | -0.000 (n=227) | -0.006 (n=44) | -0.001 (n=111) |
| total · T | +0.857 (n=119) | +0.261 (n=161) | +0.083 (n=169) | +0.035 (n=172) | +0.037 (n=27) | +0.172 (n=93) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 377 | +0.058 (0.23) | – | – | – |
| spread · A · D | 423 | +0.137 (0.65) | – | – | – |
| spread · B · E | 377 | -0.017 (-0.08) | – | – | – |
| spread · B · D | 423 | -0.040 (-0.18) | – | – | – |
| ml · A · E | 376 | – | 0.2197 | 0.2105 | +0.0091 (2.47) |
| ml · A · D | 423 | – | 0.2210 | 0.2124 | +0.0087 (2.15) |
| ml · B · E | 376 | – | 0.2205 | 0.2105 | +0.0100 (2.32) |
| ml · B · D | 423 | – | 0.2220 | 0.2124 | +0.0097 (2.42) |
| total · T · E | 377 | +0.017 (0.06) | – | – | – |
| total · T · D | 423 | -0.349 (-1.43) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._