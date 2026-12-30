# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **422** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · +1% | 129 · -4% | 193 · -4% | 284 · -9% | 328 · -6% | 48 · -1% |
| H6 | 76 · -13% | 136 · -9% | 228 · -2% | 329 · -5% | 370 · -4% | 52 · -1% |
| D | 85 · -6% | 147 · -8% | 234 · -1% | 319 · -4% | 380 · -4% | 42 · +4% |
| L | 95 · -18% | 162 · -10% | 224 · +3% | 317 · +0% | 365 · -1% | 54 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 60 · +19% | 79 · +7% | 14 · +10%* |
| D+fade | 49 · -19% | 71 · -12% | 99 · -4% | 117 · -4% | 118 · -5% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 88 · -9% | 131 · -5% | 198 · -2% | 288 · -7% | 332 · -2% | 44 · -26% |
| H6 | 106 · -2% | 162 · -5% | 238 · -4% | 330 · -5% | 377 · -5% | 45 · -18% |
| D | 101 · +2% | 163 · -3% | 232 · -4% | 333 · -6% | 386 · -6% | 36 · -10% |
| L | 93 · -8% | 155 · -2% | 235 · -9% | 301 · -5% | 356 · -6% | 63 · -19% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 43 · +2% | 65 · -4% | 95 · -8% | 121 · -12% | 128 · -14% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -21% | 126 · -18% | 195 · -14% | 277 · -6% | 323 · -8% | 52 · -11% |
| H6 | 86 · -19% | 148 · -5% | 222 · -7% | 324 · -6% | 374 · -6% | 48 · +8% |
| D | 86 · -9% | 157 · -7% | 231 · -6% | 328 · -6% | 380 · -5% | 42 · -11% |
| L | 104 · -12% | 163 · -9% | 230 · -2% | 324 · -3% | 371 · -3% | 47 · -7% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 70 · +10% | 84 · +14% | 13 · -30%* |
| D+fade | 56 · -14% | 84 · -5% | 108 · -13% | 139 · -20% | 143 · -20% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 85 · -12% | 130 · -16% | 203 · -12% | 287 · -10% | 327 · -12% | 48 · -5% |
| H6 | 104 · -19% | 171 · -15% | 247 · -10% | 335 · -9% | 378 · -8% | 44 · -17% |
| D | 100 · -10% | 157 · -10% | 238 · -5% | 335 · -8% | 378 · -10% | 44 · +17% |
| L | 99 · -4% | 151 · -17% | 227 · -11% | 312 · -10% | 364 · -12% | 54 · +15% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 52 · -15% | 79 · -8% | 111 · -7% | 139 · -12% | 145 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 80 · -19% | 119 · -13% | 189 · -8% | 276 · -4% | 100 · -18% |
| H6 | 31 · -39% | 103 · -24% | 161 · -16% | 227 · -10% | 322 · -12% | 100 · -1% |
| D | 33 · -36% | 109 · -16% | 169 · -10% | 241 · -14% | 326 · -9% | 96 · -13% |
| L | 36 · -52% | 112 · -13% | 172 · -7% | 247 · -12% | 334 · -9% | 85 · -15% |
| D+conf | 3 · +28%* | 12 · +27%* | 27 · +13%* | 44 · +13% | 62 · +17% | 30 · +14% |
| D+fade | 23 · -42%* | 67 · -23% | 93 · -16% | 122 · -22% | 137 · -18% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.073 (n=193) | +0.013 (n=228) | +0.013 (n=234) | -0.009 (n=224) | -0.167 (n=42) | +0.020 (n=99) |
| spread · B | +0.015 (n=198) | +0.088 (n=238) | +0.026 (n=232) | +0.072 (n=235) | -0.289 (n=38) | +0.042 (n=95) |
| ml · A | -0.003 (n=195) | -0.003 (n=222) | -0.001 (n=231) | -0.000 (n=230) | -0.002 (n=44) | -0.003 (n=108) |
| ml · B | -0.005 (n=203) | -0.001 (n=247) | -0.002 (n=238) | -0.000 (n=227) | -0.006 (n=44) | -0.001 (n=111) |
| total · T | +0.857 (n=119) | +0.261 (n=161) | +0.083 (n=169) | +0.035 (n=172) | +0.037 (n=27) | +0.172 (n=93) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 376 | +0.059 (0.23) | – | – | – |
| spread · A · D | 422 | +0.130 (0.61) | – | – | – |
| spread · B · E | 376 | -0.012 (-0.05) | – | – | – |
| spread · B · D | 422 | -0.046 (-0.21) | – | – | – |
| ml · A · E | 375 | – | 0.2195 | 0.2103 | +0.0092 (2.48) |
| ml · A · D | 422 | – | 0.2209 | 0.2121 | +0.0088 (2.19) |
| ml · B · E | 375 | – | 0.2203 | 0.2103 | +0.0100 (2.31) |
| ml · B · D | 422 | – | 0.2219 | 0.2121 | +0.0098 (2.44) |
| total · T · E | 376 | +0.022 (0.08) | – | – | – |
| total · T · D | 422 | -0.351 (-1.44) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._