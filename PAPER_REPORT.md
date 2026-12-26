# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **389** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 115 · -4% | 177 · -4% | 263 · -10% | 304 · -7% | 42 · -5% |
| H6 | 65 · -16% | 124 · -10% | 211 · -4% | 303 · -6% | 338 · -6% | 51 · -3% |
| D | 75 · -8% | 133 · -10% | 214 · -4% | 293 · -5% | 349 · -5% | 40 · -0% |
| L | 85 · -22% | 147 · -11% | 204 · +1% | 293 · -1% | 335 · -3% | 51 · -21% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 14 · +10%* |
| D+fade | 42 · -23% | 61 · -16% | 86 · -10% | 103 · -10% | 104 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -9% | 119 · -4% | 181 · -1% | 261 · -7% | 302 · -3% | 44 · -26% |
| H6 | 98 · +0% | 149 · -3% | 219 · -5% | 303 · -6% | 347 · -6% | 42 · -17% |
| D | 94 · +3% | 150 · -1% | 215 · -3% | 309 · -6% | 359 · -7% | 30 · -24% |
| L | 88 · -7% | 143 · -0% | 217 · -7% | 277 · -4% | 330 · -5% | 56 · -26% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 39 · +2% | 57 · -4% | 85 · -11% | 110 · -16% | 117 · -17% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -21% | 115 · -15% | 180 · -13% | 257 · -7% | 298 · -10% | 47 · -2% |
| H6 | 75 · -26% | 135 · -8% | 204 · -11% | 299 · -10% | 343 · -8% | 46 · +3% |
| D | 76 · -17% | 141 · -13% | 210 · -11% | 302 · -9% | 350 · -8% | 39 · -19% |
| L | 92 · -21% | 146 · -16% | 210 · -7% | 298 · -7% | 341 · -7% | 44 · -0% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 78 · +19% | 11 · -44%* |
| D+fade | 50 · -26% | 73 · -17% | 95 · -24% | 125 · -27% | 129 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -8% | 118 · -13% | 183 · -9% | 262 · -8% | 299 · -11% | 46 · -5% |
| H6 | 96 · -13% | 157 · -12% | 226 · -8% | 310 · -8% | 348 · -8% | 41 · -15% |
| D | 93 · -3% | 146 · -4% | 221 · -1% | 313 · -6% | 350 · -8% | 39 · +3% |
| L | 94 · -1% | 138 · -11% | 210 · -8% | 289 · -7% | 337 · -10% | 48 · +10% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 49 · -10% | 73 · -2% | 101 · -5% | 128 · -11% | 133 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 172 · -6% | 255 · -1% | 91 · -20% |
| H6 | 26 · -34%* | 92 · -25% | 148 · -18% | 206 · -11% | 293 · -13% | 96 · +2% |
| D | 29 · -41%* | 98 · -18% | 155 · -11% | 222 · -17% | 299 · -11% | 90 · -11% |
| L | 32 · -58% | 100 · -16% | 157 · -10% | 225 · -14% | 305 · -12% | 81 · -18% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 29 · +18%* |
| D+fade | 20 · -43%* | 58 · -24% | 83 · -15% | 109 · -25% | 123 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.102 (n=177) | +0.028 (n=211) | +0.014 (n=214) | +0.000 (n=204) | -0.175 (n=40) | +0.012 (n=86) |
| spread · B | +0.022 (n=181) | +0.119 (n=219) | +0.028 (n=215) | +0.088 (n=217) | -0.364 (n=33) | +0.035 (n=85) |
| ml · A | -0.002 (n=180) | -0.003 (n=204) | -0.001 (n=210) | -0.000 (n=210) | -0.002 (n=42) | -0.003 (n=95) |
| ml · B | -0.006 (n=183) | -0.001 (n=226) | -0.001 (n=221) | +0.000 (n=210) | -0.005 (n=38) | -0.001 (n=101) |
| total · T | +0.973 (n=110) | +0.243 (n=148) | +0.090 (n=155) | +0.025 (n=157) | +0.038 (n=26) | +0.181 (n=83) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 346 | +0.013 (0.05) | – | – | – |
| spread · A · D | 389 | -0.015 (-0.07) | – | – | – |
| spread · B · E | 346 | +0.023 (0.10) | – | – | – |
| spread · B · D | 389 | -0.003 (-0.01) | – | – | – |
| ml · A · E | 345 | – | 0.2240 | 0.2141 | +0.0099 (2.60) |
| ml · A · D | 389 | – | 0.2243 | 0.2137 | +0.0106 (2.59) |
| ml · B · E | 345 | – | 0.2227 | 0.2141 | +0.0086 (1.91) |
| ml · B · D | 389 | – | 0.2226 | 0.2137 | +0.0089 (2.10) |
| total · T · E | 346 | +0.076 (0.25) | – | – | – |
| total · T · D | 389 | -0.437 (-1.71) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._