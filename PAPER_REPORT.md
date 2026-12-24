# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **385** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 56 · -2% | 114 · -3% | 176 · -4% | 260 · -11% | 300 · -7% | 42 · -5% |
| H6 | 64 · -14% | 123 · -9% | 210 · -3% | 300 · -6% | 335 · -6% | 50 · -5% |
| D | 74 · -7% | 132 · -9% | 213 · -3% | 290 · -5% | 346 · -6% | 39 · -2% |
| L | 84 · -21% | 146 · -10% | 203 · +1% | 291 · -1% | 332 · -3% | 50 · -24% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 13 · +4%* |
| D+fade | 41 · -21% | 60 · -15% | 85 · -9% | 101 · -10% | 102 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 76 · -8% | 118 · -3% | 179 · +0% | 258 · -7% | 298 · -3% | 44 · -26% |
| H6 | 97 · +1% | 148 · -3% | 218 · -4% | 299 · -7% | 343 · -7% | 42 · -17% |
| D | 93 · +5% | 148 · -1% | 213 · -3% | 305 · -6% | 355 · -7% | 30 · -24% |
| L | 87 · -6% | 142 · +0% | 216 · -7% | 273 · -5% | 326 · -6% | 56 · -26% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 38 · +5% | 56 · -2% | 84 · -10% | 108 · -16% | 115 · -18% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 59 · -20% | 114 · -14% | 178 · -13% | 254 · -8% | 295 · -11% | 46 · +0% |
| H6 | 74 · -25% | 134 · -8% | 202 · -11% | 296 · -9% | 340 · -8% | 45 · +0% |
| D | 75 · -16% | 140 · -12% | 208 · -11% | 299 · -8% | 347 · -8% | 38 · -17% |
| L | 91 · -20% | 145 · -15% | 208 · -7% | 296 · -6% | 338 · -6% | 43 · -4% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 78 · +19% | 11 · -44%* |
| D+fade | 49 · -24% | 72 · -16% | 94 · -23% | 123 · -26% | 127 · -26% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 76 · -7% | 117 · -12% | 180 · -8% | 259 · -8% | 296 · -10% | 45 · -3% |
| H6 | 95 · -12% | 156 · -11% | 224 · -7% | 306 · -8% | 344 · -8% | 41 · -15% |
| D | 92 · -2% | 145 · -3% | 218 · -2% | 309 · -6% | 346 · -8% | 39 · +3% |
| L | 93 · +0% | 137 · -11% | 208 · -8% | 286 · -7% | 333 · -10% | 48 · +10% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 48 · -8% | 72 · -1% | 100 · -4% | 126 · -10% | 131 · -13% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 75 · -19% | 109 · -13% | 171 · -6% | 254 · -2% | 88 · -22% |
| H6 | 26 · -34%* | 91 · -27% | 146 · -19% | 204 · -12% | 291 · -14% | 94 · +4% |
| D | 29 · -41%* | 97 · -19% | 153 · -13% | 220 · -18% | 297 · -11% | 88 · -11% |
| L | 32 · -58% | 99 · -17% | 155 · -11% | 223 · -15% | 302 · -12% | 80 · -19% |
| D+conf | 3 · +28%* | 11 · +21%* | 25 · +7%* | 40 · +10% | 56 · +19% | 28 · +16%* |
| D+fade | 20 · -43%* | 58 · -24% | 83 · -15% | 109 · -25% | 123 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.114 (n=176) | +0.014 (n=210) | +0.014 (n=213) | +0.000 (n=203) | -0.175 (n=40) | +0.012 (n=85) |
| spread · B | +0.045 (n=179) | +0.106 (n=218) | +0.023 (n=213) | +0.088 (n=216) | -0.364 (n=33) | +0.036 (n=84) |
| ml · A | -0.002 (n=178) | -0.003 (n=202) | -0.002 (n=208) | -0.000 (n=208) | -0.002 (n=42) | -0.003 (n=94) |
| ml · B | -0.006 (n=180) | -0.001 (n=224) | -0.001 (n=218) | +0.000 (n=208) | -0.005 (n=38) | -0.001 (n=100) |
| total · T | +0.954 (n=109) | +0.247 (n=146) | +0.085 (n=153) | +0.026 (n=155) | -0.040 (n=25) | +0.181 (n=83) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 342 | +0.023 (0.09) | – | – | – |
| spread · A · D | 385 | +0.006 (0.03) | – | – | – |
| spread · B · E | 342 | +0.063 (0.26) | – | – | – |
| spread · B · D | 385 | +0.013 (0.06) | – | – | – |
| ml · A · E | 341 | – | 0.2233 | 0.2137 | +0.0096 (2.53) |
| ml · A · D | 385 | – | 0.2237 | 0.2136 | +0.0101 (2.46) |
| ml · B · E | 341 | – | 0.2213 | 0.2137 | +0.0077 (1.71) |
| ml · B · D | 385 | – | 0.2222 | 0.2136 | +0.0086 (2.03) |
| total · T · E | 342 | +0.028 (0.09) | – | – | – |
| total · T · D | 385 | -0.480 (-1.88) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._