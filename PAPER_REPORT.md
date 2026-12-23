# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **368** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -1% | 110 · -5% | 168 · -6% | 248 · -12% | 286 · -9% | 40 · +0% |
| H6 | 63 · -13% | 120 · -10% | 203 · -3% | 287 · -6% | 320 · -6% | 48 · -1% |
| D | 73 · -6% | 127 · -10% | 205 · -3% | 276 · -4% | 330 · -4% | 38 · +0% |
| L | 82 · -21% | 141 · -11% | 196 · +1% | 278 · -1% | 317 · -2% | 48 · -20% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 54 · +25% | 71 · +11% | 13 · +4%* |
| D+fade | 40 · -19% | 58 · -15% | 80 · -8% | 95 · -8% | 96 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 72 · -10% | 112 · -6% | 170 · -2% | 245 · -8% | 283 · -4% | 43 · -24% |
| H6 | 94 · +0% | 141 · -3% | 207 · -6% | 285 · -7% | 326 · -8% | 42 · -17% |
| D | 89 · +3% | 142 · -1% | 203 · -3% | 290 · -7% | 339 · -8% | 29 · -21%* |
| L | 83 · -8% | 134 · +1% | 203 · -8% | 259 · -5% | 311 · -7% | 54 · -26% |
| D+conf | 11 · +5%* | 24 · -12%* | 32 · -4% | 53 · -6% | 64 · -4% | 5 · +14%* |
| D+fade | 36 · +5% | 52 · +2% | 79 · -9% | 103 · -15% | 110 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 56 · -19% | 109 · -12% | 167 · -14% | 242 · -8% | 282 · -11% | 43 · +7% |
| H6 | 72 · -23% | 132 · -6% | 192 · -10% | 283 · -8% | 325 · -6% | 43 · -3% |
| D | 74 · -14% | 135 · -11% | 199 · -10% | 285 · -7% | 330 · -6% | 38 · -17% |
| L | 89 · -21% | 139 · -14% | 200 · -6% | 282 · -5% | 322 · -4% | 42 · -1% |
| D+conf | 6 · +31%* | 24 · +41%* | 41 · +30% | 62 · +16% | 74 · +21% | 11 · -44%* |
| D+fade | 49 · -24% | 70 · -17% | 91 · -23% | 118 · -25% | 121 · -24% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 71 · -7% | 111 · -12% | 170 · -9% | 247 · -8% | 281 · -10% | 44 · -8% |
| H6 | 92 · -12% | 151 · -10% | 215 · -7% | 293 · -8% | 330 · -7% | 38 · -21% |
| D | 88 · -0% | 139 · -1% | 209 · -1% | 295 · -6% | 329 · -8% | 39 · +3% |
| L | 88 · +1% | 130 · -9% | 197 · -7% | 272 · -7% | 317 · -9% | 47 · +5% |
| D+conf | 12 · +18%* | 19 · +4%* | 35 · -18% | 57 · -3% | 61 · +1% | 17 · -1%* |
| D+fade | 47 · -11% | 70 · -2% | 97 · -7% | 123 · -12% | 127 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 107 · -11% | 166 · -7% | 243 · -3% | 83 · -29% |
| H6 | 26 · -34%* | 89 · -27% | 142 · -18% | 198 · -11% | 280 · -13% | 88 · +4% |
| D | 29 · -41%* | 93 · -22% | 147 · -13% | 211 · -19% | 286 · -11% | 82 · -9% |
| L | 31 · -57% | 96 · -18% | 148 · -11% | 215 · -15% | 292 · -12% | 73 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 27 · +13%* |
| D+fade | 20 · -43%* | 54 · -29% | 79 · -18% | 103 · -28% | 117 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.065 (n=168) | +0.030 (n=203) | +0.015 (n=205) | -0.005 (n=196) | -0.175 (n=40) | +0.000 (n=80) |
| spread · B | +0.035 (n=170) | +0.092 (n=207) | +0.030 (n=203) | +0.074 (n=203) | -0.375 (n=32) | +0.051 (n=79) |
| ml · A | -0.003 (n=167) | -0.003 (n=192) | -0.001 (n=199) | -0.000 (n=200) | -0.002 (n=41) | -0.003 (n=91) |
| ml · B | -0.006 (n=170) | -0.001 (n=215) | -0.001 (n=209) | +0.000 (n=197) | -0.006 (n=35) | -0.001 (n=97) |
| total · T | +0.935 (n=107) | +0.261 (n=142) | +0.088 (n=147) | +0.014 (n=148) | -0.087 (n=23) | +0.203 (n=79) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 326 | -0.051 (-0.19) | – | – | – |
| spread · A · D | 368 | +0.014 (0.06) | – | – | – |
| spread · B · E | 326 | -0.049 (-0.20) | – | – | – |
| spread · B · D | 368 | -0.015 (-0.07) | – | – | – |
| ml · A · E | 325 | – | 0.2219 | 0.2124 | +0.0094 (2.42) |
| ml · A · D | 368 | – | 0.2225 | 0.2133 | +0.0092 (2.18) |
| ml · B · E | 325 | – | 0.2208 | 0.2124 | +0.0084 (1.84) |
| ml · B · D | 368 | – | 0.2219 | 0.2133 | +0.0086 (1.98) |
| total · T · E | 326 | +0.016 (0.05) | – | – | – |
| total · T · D | 368 | -0.457 (-1.78) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._