# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **370** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -1% | 111 · -4% | 169 · -5% | 249 · -12% | 288 · -8% | 40 · +0% |
| H6 | 63 · -13% | 120 · -10% | 203 · -3% | 288 · -6% | 321 · -6% | 49 · -3% |
| D | 73 · -6% | 128 · -11% | 206 · -4% | 277 · -5% | 331 · -5% | 39 · -2% |
| L | 82 · -21% | 142 · -12% | 197 · +0% | 279 · -1% | 318 · -2% | 49 · -22% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 54 · +25% | 71 · +11% | 13 · +4%* |
| D+fade | 40 · -19% | 58 · -15% | 80 · -8% | 95 · -8% | 96 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 73 · -9% | 114 · -5% | 172 · -1% | 247 · -7% | 285 · -4% | 43 · -24% |
| H6 | 94 · +0% | 142 · -3% | 209 · -5% | 287 · -7% | 328 · -7% | 42 · -17% |
| D | 89 · +3% | 142 · -1% | 203 · -3% | 292 · -6% | 341 · -7% | 29 · -21%* |
| L | 83 · -8% | 134 · +1% | 205 · -7% | 261 · -5% | 313 · -6% | 54 · -26% |
| D+conf | 11 · +5%* | 24 · -12%* | 32 · -4% | 55 · -2% | 66 · -1% | 5 · +14%* |
| D+fade | 36 · +5% | 52 · +2% | 79 · -9% | 103 · -15% | 110 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 56 · -19% | 109 · -12% | 168 · -13% | 243 · -7% | 283 · -10% | 44 · +5% |
| H6 | 72 · -23% | 132 · -6% | 192 · -10% | 284 · -8% | 326 · -6% | 44 · -1% |
| D | 74 · -14% | 135 · -11% | 200 · -10% | 287 · -7% | 332 · -6% | 38 · -17% |
| L | 89 · -21% | 139 · -14% | 201 · -7% | 284 · -5% | 324 · -5% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 41 · +30% | 62 · +16% | 74 · +21% | 11 · -44%* |
| D+fade | 49 · -24% | 70 · -17% | 91 · -23% | 119 · -26% | 122 · -25% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 72 · -5% | 112 · -11% | 172 · -7% | 249 · -7% | 283 · -10% | 44 · -8% |
| H6 | 92 · -12% | 151 · -10% | 216 · -7% | 295 · -7% | 332 · -6% | 38 · -21% |
| D | 88 · -0% | 139 · -1% | 210 · -1% | 297 · -5% | 331 · -7% | 39 · +3% |
| L | 88 · +1% | 130 · -9% | 198 · -7% | 274 · -7% | 319 · -9% | 47 · +5% |
| D+conf | 12 · +18%* | 19 · +4%* | 36 · -16% | 59 · -1% | 63 · +4% | 17 · -1%* |
| D+fade | 47 · -11% | 70 · -2% | 97 · -7% | 123 · -12% | 127 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 107 · -11% | 166 · -7% | 243 · -3% | 85 · -26% |
| H6 | 26 · -34%* | 89 · -27% | 142 · -18% | 198 · -11% | 282 · -13% | 88 · +4% |
| D | 29 · -41%* | 94 · -21% | 148 · -12% | 212 · -18% | 287 · -11% | 83 · -10% |
| L | 31 · -57% | 97 · -17% | 149 · -10% | 216 · -14% | 293 · -11% | 74 · -20% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 27 · +13%* |
| D+fade | 20 · -43%* | 55 · -27% | 80 · -16% | 104 · -27% | 118 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.107 (n=169) | +0.030 (n=203) | +0.015 (n=206) | -0.005 (n=197) | -0.175 (n=40) | +0.000 (n=80) |
| spread · B | +0.099 (n=172) | +0.129 (n=209) | +0.030 (n=203) | +0.088 (n=205) | -0.375 (n=32) | +0.051 (n=79) |
| ml · A | -0.002 (n=168) | -0.003 (n=192) | -0.001 (n=200) | -0.000 (n=201) | -0.002 (n=41) | -0.003 (n=91) |
| ml · B | -0.005 (n=172) | -0.000 (n=216) | -0.001 (n=210) | +0.000 (n=198) | -0.005 (n=36) | -0.001 (n=97) |
| total · T | +0.935 (n=107) | +0.261 (n=142) | +0.095 (n=148) | +0.020 (n=149) | -0.087 (n=23) | +0.212 (n=80) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 328 | -0.022 (-0.08) | – | – | – |
| spread · A · D | 370 | +0.012 (0.05) | – | – | – |
| spread · B · E | 328 | -0.008 (-0.04) | – | – | – |
| spread · B · D | 370 | -0.001 (-0.00) | – | – | – |
| ml · A · E | 327 | – | 0.2222 | 0.2131 | +0.0092 (2.36) |
| ml · A · D | 370 | – | 0.2228 | 0.2134 | +0.0094 (2.25) |
| ml · B · E | 327 | – | 0.2208 | 0.2131 | +0.0077 (1.70) |
| ml · B · D | 370 | – | 0.2217 | 0.2134 | +0.0083 (1.93) |
| total · T · E | 328 | +0.030 (0.10) | – | – | – |
| total · T · D | 370 | -0.435 (-1.69) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._