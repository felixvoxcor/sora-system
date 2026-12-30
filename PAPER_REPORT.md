# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **417** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 63 · -0% | 126 · -3% | 190 · -4% | 280 · -8% | 324 · -5% | 47 · +1% |
| H6 | 74 · -13% | 133 · -9% | 225 · -2% | 324 · -4% | 365 · -4% | 52 · -1% |
| D | 84 · -7% | 144 · -7% | 231 · -1% | 314 · -3% | 375 · -3% | 42 · +4% |
| L | 94 · -19% | 158 · -8% | 220 · +4% | 312 · +1% | 360 · +0% | 54 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 59 · +21% | 78 · +9% | 14 · +10%* |
| D+fade | 48 · -21% | 69 · -12% | 97 · -4% | 115 · -4% | 116 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 87 · -8% | 130 · -5% | 195 · -1% | 283 · -6% | 327 · -1% | 44 · -26% |
| H6 | 105 · -1% | 160 · -4% | 234 · -4% | 325 · -5% | 372 · -5% | 45 · -18% |
| D | 101 · +2% | 160 · -2% | 228 · -3% | 329 · -5% | 382 · -5% | 35 · -8% |
| L | 93 · -8% | 153 · -2% | 231 · -9% | 297 · -5% | 352 · -6% | 62 · -17% |
| D+conf | 13 · -11%* | 27 · -22%* | 37 · -12% | 62 · -7% | 73 · -6% | 6 · +27%* |
| D+fade | 43 · +2% | 63 · -4% | 93 · -8% | 119 · -12% | 126 · -14% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 67 · -23% | 124 · -18% | 192 · -14% | 274 · -5% | 319 · -8% | 51 · -10% |
| H6 | 84 · -19% | 145 · -5% | 219 · -7% | 321 · -6% | 369 · -5% | 48 · +8% |
| D | 84 · -9% | 154 · -6% | 228 · -6% | 324 · -5% | 375 · -5% | 42 · -11% |
| L | 101 · -11% | 159 · -8% | 226 · -2% | 320 · -3% | 366 · -3% | 47 · -7% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 69 · +12% | 83 · +16% | 13 · -30%* |
| D+fade | 54 · -15% | 81 · -4% | 105 · -13% | 136 · -19% | 140 · -19% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -12% | 129 · -16% | 200 · -10% | 282 · -9% | 322 · -11% | 48 · -5% |
| H6 | 103 · -19% | 169 · -14% | 242 · -9% | 330 · -8% | 373 · -8% | 44 · -17% |
| D | 99 · -9% | 156 · -9% | 234 · -4% | 331 · -7% | 374 · -9% | 43 · +19% |
| L | 98 · -3% | 149 · -16% | 223 · -11% | 308 · -10% | 359 · -11% | 54 · +15% |
| D+conf | 16 · -11%* | 24 · -18%* | 43 · -22% | 67 · -6% | 74 · -1% | 17 · -1%* |
| D+fade | 51 · -13% | 78 · -7% | 108 · -7% | 136 · -11% | 142 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 77 · -16% | 115 · -12% | 185 · -7% | 271 · -3% | 100 · -18% |
| H6 | 29 · -34%* | 99 · -23% | 157 · -15% | 223 · -9% | 318 · -12% | 99 · -2% |
| D | 31 · -32% | 106 · -13% | 165 · -8% | 237 · -14% | 322 · -8% | 95 · -14% |
| L | 34 · -49% | 108 · -12% | 168 · -6% | 243 · -11% | 330 · -9% | 84 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 27 · +13%* | 44 · +13% | 62 · +17% | 30 · +14% |
| D+fade | 21 · -37%* | 64 · -19% | 90 · -13% | 119 · -20% | 134 · -16% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.089 (n=190) | +0.022 (n=225) | +0.022 (n=231) | +0.000 (n=220) | -0.167 (n=42) | +0.021 (n=97) |
| spread · B | +0.036 (n=195) | +0.107 (n=234) | +0.044 (n=228) | +0.082 (n=231) | -0.243 (n=37) | +0.043 (n=93) |
| ml · A | -0.002 (n=192) | -0.003 (n=219) | -0.001 (n=228) | +0.000 (n=226) | -0.002 (n=44) | -0.002 (n=105) |
| ml · B | -0.005 (n=200) | -0.001 (n=242) | -0.001 (n=234) | +0.000 (n=223) | -0.004 (n=43) | -0.000 (n=108) |
| total · T | +0.922 (n=115) | +0.261 (n=157) | +0.091 (n=165) | +0.036 (n=168) | +0.037 (n=27) | +0.178 (n=90) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 371 | +0.068 (0.27) | – | – | – |
| spread · A · D | 417 | +0.128 (0.61) | – | – | – |
| spread · B · E | 371 | +0.007 (0.03) | – | – | – |
| spread · B · D | 417 | -0.025 (-0.11) | – | – | – |
| ml · A · E | 370 | – | 0.2209 | 0.2115 | +0.0094 (2.52) |
| ml · A · D | 417 | – | 0.2222 | 0.2132 | +0.0090 (2.22) |
| ml · B · E | 370 | – | 0.2213 | 0.2115 | +0.0098 (2.24) |
| ml · B · D | 417 | – | 0.2228 | 0.2132 | +0.0096 (2.38) |
| total · T · E | 371 | +0.084 (0.28) | – | – | – |
| total · T · D | 417 | -0.310 (-1.26) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._