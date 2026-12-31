# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **424** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · +1% | 129 · -4% | 193 · -4% | 285 · -8% | 330 · -5% | 48 · -1% |
| H6 | 76 · -13% | 136 · -9% | 229 · -2% | 330 · -4% | 372 · -4% | 52 · -1% |
| D | 85 · -6% | 147 · -8% | 235 · -1% | 321 · -3% | 382 · -3% | 42 · +4% |
| L | 95 · -18% | 162 · -10% | 224 · +3% | 317 · +0% | 366 · -0% | 55 · -17% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 60 · +19% | 79 · +7% | 14 · +10%* |
| D+fade | 49 · -19% | 71 · -12% | 100 · -3% | 118 · -4% | 119 · -4% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 89 · -10% | 132 · -6% | 199 · -2% | 289 · -7% | 333 · -2% | 45 · -28% |
| H6 | 107 · -3% | 163 · -6% | 239 · -5% | 331 · -5% | 378 · -5% | 46 · -20% |
| D | 102 · +1% | 164 · -4% | 234 · -4% | 335 · -6% | 388 · -6% | 36 · -10% |
| L | 93 · -8% | 155 · -2% | 236 · -9% | 303 · -5% | 358 · -6% | 63 · -19% |
| D+conf | 13 · -11%* | 27 · -22%* | 38 · -15% | 63 · -9% | 74 · -7% | 6 · +27%* |
| D+fade | 43 · +2% | 65 · -4% | 95 · -8% | 121 · -12% | 128 · -14% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 68 · -21% | 126 · -18% | 195 · -14% | 277 · -6% | 324 · -8% | 53 · -9% |
| H6 | 86 · -19% | 148 · -5% | 222 · -7% | 324 · -6% | 375 · -5% | 49 · +6% |
| D | 86 · -9% | 157 · -7% | 231 · -6% | 329 · -5% | 381 · -5% | 43 · -11% |
| L | 104 · -12% | 163 · -9% | 230 · -2% | 324 · -3% | 371 · -3% | 49 · -10% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 70 · +10% | 84 · +14% | 14 · -26%* |
| D+fade | 56 · -14% | 84 · -5% | 108 · -13% | 140 · -19% | 144 · -19% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 86 · -13% | 131 · -17% | 204 · -12% | 288 · -11% | 328 · -12% | 49 · -7% |
| H6 | 105 · -20% | 172 · -15% | 248 · -10% | 337 · -9% | 380 · -9% | 44 · -17% |
| D | 101 · -11% | 158 · -10% | 239 · -5% | 337 · -8% | 380 · -9% | 44 · +17% |
| L | 99 · -4% | 151 · -17% | 228 · -12% | 314 · -10% | 366 · -12% | 54 · +15% |
| D+conf | 16 · -11%* | 24 · -18%* | 44 · -24% | 68 · -7% | 75 · -2% | 17 · -1%* |
| D+fade | 53 · -17% | 80 · -9% | 112 · -8% | 140 · -12% | 146 · -16% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 80 · -19% | 119 · -13% | 189 · -8% | 277 · -4% | 101 · -17% |
| H6 | 31 · -39% | 103 · -24% | 161 · -16% | 227 · -10% | 322 · -12% | 102 · -3% |
| D | 33 · -36% | 109 · -16% | 169 · -10% | 242 · -15% | 327 · -9% | 97 · -12% |
| L | 36 · -52% | 112 · -13% | 173 · -7% | 248 · -12% | 336 · -10% | 85 · -15% |
| D+conf | 3 · +28%* | 12 · +27%* | 27 · +13%* | 44 · +13% | 62 · +17% | 30 · +14% |
| D+fade | 23 · -42%* | 67 · -23% | 93 · -16% | 122 · -22% | 137 · -18% | 1 · -100%* |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 137. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.073 (n=193) | +0.022 (n=229) | +0.021 (n=235) | -0.009 (n=224) | -0.167 (n=42) | +0.040 (n=100) |
| spread · B | +0.010 (n=199) | +0.079 (n=239) | +0.030 (n=234) | +0.072 (n=236) | -0.289 (n=38) | +0.042 (n=95) |
| ml · A | -0.003 (n=195) | -0.003 (n=222) | -0.001 (n=231) | -0.000 (n=230) | -0.002 (n=44) | -0.003 (n=108) |
| ml · B | -0.005 (n=204) | -0.001 (n=248) | -0.002 (n=239) | -0.000 (n=228) | -0.006 (n=44) | -0.001 (n=112) |
| total · T | +0.857 (n=119) | +0.261 (n=161) | +0.083 (n=169) | +0.040 (n=173) | +0.037 (n=27) | +0.172 (n=93) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 378 | +0.058 (0.23) | – | – | – |
| spread · A · D | 424 | +0.137 (0.65) | – | – | – |
| spread · B · E | 378 | -0.032 (-0.14) | – | – | – |
| spread · B · D | 424 | -0.050 (-0.23) | – | – | – |
| ml · A · E | 377 | – | 0.2192 | 0.2101 | +0.0091 (2.46) |
| ml · A · D | 424 | – | 0.2206 | 0.2120 | +0.0086 (2.15) |
| ml · B · E | 377 | – | 0.2203 | 0.2101 | +0.0102 (2.38) |
| ml · B · D | 424 | – | 0.2218 | 0.2120 | +0.0098 (2.46) |
| total · T · E | 378 | +0.017 (0.06) | – | – | – |
| total · T · D | 424 | -0.351 (-1.44) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._