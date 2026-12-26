# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **388** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 115 · -4% | 177 · -4% | 262 · -10% | 303 · -7% | 42 · -5% |
| H6 | 65 · -16% | 124 · -10% | 211 · -4% | 303 · -6% | 338 · -6% | 50 · -5% |
| D | 75 · -8% | 133 · -10% | 214 · -4% | 293 · -5% | 349 · -5% | 39 · -2% |
| L | 85 · -22% | 147 · -11% | 204 · +1% | 293 · -1% | 335 · -3% | 50 · -24% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 13 · +4%* |
| D+fade | 42 · -23% | 61 · -16% | 86 · -10% | 103 · -10% | 104 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -9% | 119 · -4% | 180 · -0% | 260 · -7% | 301 · -2% | 44 · -26% |
| H6 | 98 · +0% | 149 · -3% | 219 · -5% | 302 · -6% | 346 · -7% | 42 · -17% |
| D | 94 · +3% | 149 · -2% | 214 · -4% | 308 · -6% | 358 · -7% | 30 · -24% |
| L | 88 · -7% | 143 · -0% | 217 · -7% | 276 · -4% | 329 · -6% | 56 · -26% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 39 · +2% | 57 · -4% | 85 · -11% | 110 · -16% | 117 · -17% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -21% | 115 · -15% | 180 · -13% | 256 · -8% | 297 · -11% | 47 · -2% |
| H6 | 75 · -26% | 135 · -8% | 204 · -11% | 299 · -10% | 343 · -8% | 45 · +0% |
| D | 76 · -17% | 141 · -13% | 210 · -11% | 302 · -9% | 350 · -8% | 38 · -17% |
| L | 92 · -21% | 146 · -16% | 210 · -7% | 298 · -7% | 341 · -7% | 43 · -4% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 78 · +19% | 11 · -44%* |
| D+fade | 50 · -26% | 73 · -17% | 95 · -24% | 125 · -27% | 129 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -8% | 118 · -13% | 182 · -8% | 261 · -8% | 298 · -10% | 46 · -5% |
| H6 | 96 · -13% | 157 · -12% | 226 · -8% | 309 · -9% | 347 · -8% | 41 · -15% |
| D | 93 · -3% | 146 · -4% | 220 · -2% | 312 · -7% | 349 · -9% | 39 · +3% |
| L | 94 · -1% | 138 · -11% | 210 · -8% | 288 · -8% | 336 · -10% | 48 · +10% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 49 · -10% | 73 · -2% | 101 · -5% | 128 · -11% | 133 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 172 · -6% | 255 · -1% | 90 · -21% |
| H6 | 26 · -34%* | 92 · -25% | 148 · -18% | 206 · -11% | 293 · -13% | 95 · +3% |
| D | 29 · -41%* | 98 · -18% | 155 · -11% | 222 · -17% | 299 · -11% | 89 · -12% |
| L | 32 · -58% | 100 · -16% | 157 · -10% | 225 · -14% | 305 · -12% | 80 · -19% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 28 · +16%* |
| D+fade | 20 · -43%* | 58 · -24% | 83 · -15% | 109 · -25% | 123 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.102 (n=177) | +0.028 (n=211) | +0.014 (n=214) | +0.000 (n=204) | -0.175 (n=40) | +0.012 (n=86) |
| spread · B | +0.033 (n=180) | +0.119 (n=219) | +0.023 (n=214) | +0.088 (n=217) | -0.364 (n=33) | +0.035 (n=85) |
| ml · A | -0.002 (n=180) | -0.003 (n=204) | -0.001 (n=210) | -0.000 (n=210) | -0.002 (n=42) | -0.003 (n=95) |
| ml · B | -0.006 (n=182) | -0.001 (n=226) | -0.001 (n=220) | +0.000 (n=210) | -0.005 (n=38) | -0.001 (n=101) |
| total · T | +0.973 (n=110) | +0.243 (n=148) | +0.090 (n=155) | +0.025 (n=157) | +0.038 (n=26) | +0.181 (n=83) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 345 | +0.004 (0.01) | – | – | – |
| spread · A · D | 388 | -0.020 (-0.09) | – | – | – |
| spread · B · E | 345 | +0.029 (0.12) | – | – | – |
| spread · B · D | 388 | -0.015 (-0.07) | – | – | – |
| ml · A · E | 344 | – | 0.2236 | 0.2135 | +0.0100 (2.63) |
| ml · A · D | 388 | – | 0.2239 | 0.2132 | +0.0106 (2.59) |
| ml · B · E | 344 | – | 0.2218 | 0.2135 | +0.0083 (1.85) |
| ml · B · D | 388 | – | 0.2224 | 0.2132 | +0.0092 (2.16) |
| total · T · E | 345 | +0.075 (0.25) | – | – | – |
| total · T · D | 388 | -0.437 (-1.71) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._