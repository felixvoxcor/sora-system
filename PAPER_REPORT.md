# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **420** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · +1% | 128 · -3% | 192 · -4% | 283 · -8% | 327 · -6% | 47 · +1% |
| H6 | 75 · -12% | 134 · -8% | 226 · -1% | 327 · -4% | 368 · -4% | 52 · -1% |
| D | 85 · -6% | 145 · -7% | 232 · -1% | 317 · -3% | 378 · -3% | 42 · +4% |
| L | 95 · -18% | 160 · -8% | 222 · +4% | 315 · +1% | 363 · -0% | 54 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 60 · +19% | 79 · +7% | 14 · +10%* |
| D+fade | 49 · -19% | 70 · -11% | 98 · -3% | 116 · -3% | 117 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 88 · -9% | 131 · -5% | 197 · -1% | 286 · -6% | 330 · -1% | 44 · -26% |
| H6 | 105 · -1% | 160 · -4% | 236 · -4% | 328 · -4% | 375 · -5% | 45 · -18% |
| D | 101 · +2% | 161 · -2% | 230 · -3% | 331 · -5% | 384 · -5% | 36 · -10% |
| L | 93 · -8% | 154 · -1% | 233 · -9% | 299 · -5% | 354 · -6% | 63 · -19% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 43 · +2% | 64 · -2% | 94 · -7% | 120 · -12% | 127 · -13% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -21% | 125 · -17% | 194 · -14% | 276 · -5% | 322 · -8% | 51 · -10% |
| H6 | 85 · -18% | 146 · -4% | 220 · -6% | 322 · -6% | 372 · -5% | 48 · +8% |
| D | 85 · -7% | 155 · -6% | 229 · -5% | 326 · -5% | 378 · -5% | 42 · -11% |
| L | 103 · -11% | 161 · -8% | 228 · -1% | 322 · -2% | 369 · -3% | 47 · -7% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 70 · +10% | 84 · +14% | 13 · -30%* |
| D+fade | 55 · -12% | 82 · -2% | 106 · -12% | 137 · -18% | 141 · -18% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -12% | 130 · -16% | 202 · -11% | 285 · -10% | 325 · -11% | 48 · -5% |
| H6 | 103 · -19% | 169 · -14% | 245 · -9% | 333 · -8% | 376 · -8% | 44 · -17% |
| D | 99 · -9% | 156 · -9% | 236 · -4% | 333 · -7% | 376 · -9% | 44 · +17% |
| L | 98 · -3% | 150 · -16% | 225 · -11% | 310 · -10% | 362 · -12% | 54 · +15% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 51 · -13% | 78 · -7% | 109 · -6% | 137 · -10% | 143 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 79 · -18% | 117 · -14% | 187 · -8% | 274 · -4% | 100 · -18% |
| H6 | 30 · -37% | 101 · -24% | 159 · -16% | 225 · -10% | 320 · -12% | 100 · -1% |
| D | 32 · -34% | 108 · -15% | 167 · -10% | 239 · -15% | 324 · -9% | 96 · -13% |
| L | 35 · -51% | 110 · -13% | 170 · -7% | 245 · -12% | 332 · -9% | 85 · -15% |
| D+conf | 3 · +28%* | 12 · +27%* | 27 · +13%* | 44 · +13% | 62 · +17% | 30 · +14% |
| D+fade | 22 · -39%* | 66 · -22% | 92 · -15% | 121 · -21% | 136 · -17% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.083 (n=192) | +0.018 (n=226) | +0.022 (n=232) | +0.000 (n=222) | -0.167 (n=42) | +0.020 (n=98) |
| spread · B | +0.030 (n=197) | +0.093 (n=236) | +0.035 (n=230) | +0.082 (n=233) | -0.289 (n=38) | +0.043 (n=94) |
| ml · A | -0.002 (n=194) | -0.003 (n=220) | -0.001 (n=229) | +0.000 (n=228) | -0.002 (n=44) | -0.002 (n=106) |
| ml · B | -0.005 (n=202) | -0.001 (n=245) | -0.001 (n=236) | +0.000 (n=225) | -0.006 (n=44) | -0.000 (n=109) |
| total · T | +0.889 (n=117) | +0.258 (n=159) | +0.090 (n=167) | +0.035 (n=170) | +0.037 (n=27) | +0.174 (n=92) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 374 | +0.091 (0.36) | – | – | – |
| spread · A · D | 420 | +0.154 (0.73) | – | – | – |
| spread · B · E | 374 | +0.003 (0.01) | – | – | – |
| spread · B · D | 420 | -0.019 (-0.09) | – | – | – |
| ml · A · E | 373 | – | 0.2201 | 0.2110 | +0.0091 (2.43) |
| ml · A · D | 420 | – | 0.2214 | 0.2128 | +0.0086 (2.12) |
| ml · B · E | 373 | – | 0.2208 | 0.2110 | +0.0099 (2.27) |
| ml · B · D | 420 | – | 0.2224 | 0.2128 | +0.0096 (2.37) |
| total · T · E | 374 | +0.050 (0.17) | – | – | – |
| total · T · D | 420 | -0.330 (-1.35) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._