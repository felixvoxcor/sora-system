# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **322** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -5% | 97 · -10% | 149 · -12% | 215 · -18% | 251 · -13% | 37 · -2% |
| H6 | 53 · -15% | 102 · -15% | 177 · -8% | 250 · -12% | 278 · -11% | 44 · -5% |
| D | 62 · -14% | 112 · -13% | 178 · -7% | 238 · -9% | 286 · -8% | 36 · +0% |
| L | 68 · -30% | 120 · -18% | 167 · -5% | 239 · -4% | 274 · -5% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 35 · +32% | 49 · +26% | 63 · +13% | 12 · -4%* |
| D+fade | 34 · -27% | 52 · -20% | 72 · -11% | 85 · -11% | 86 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -15% | 97 · -8% | 147 · -4% | 220 · -10% | 254 · -6% | 34 · -27% |
| H6 | 74 · -0% | 119 · -5% | 176 · -5% | 250 · -6% | 286 · -7% | 36 · -30% |
| D | 70 · +3% | 118 · -2% | 172 · -3% | 251 · -7% | 295 · -7% | 27 · -22%* |
| L | 64 · -11% | 109 · -1% | 170 · -9% | 225 · -5% | 272 · -8% | 47 · -32% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 48 · -4% | 59 · -3% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 67 · -10% | 90 · -18% | 95 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · -26% | 96 · -12% | 145 · -14% | 211 · -11% | 250 · -14% | 38 · +9% |
| H6 | 64 · -26% | 112 · -11% | 166 · -13% | 251 · -8% | 283 · -6% | 39 · -9% |
| D | 65 · -27% | 118 · -18% | 171 · -13% | 249 · -7% | 288 · -6% | 34 · -25% |
| L | 77 · -33% | 117 · -23% | 169 · -10% | 243 · -5% | 280 · -5% | 38 · -7% |
| D+conf | 6 · +31%* | 22 · +45%* | 35 · +40% | 55 · +23% | 66 · +21% | 8 · -67%* |
| D+fade | 43 · -35% | 62 · -30% | 80 · -37% | 106 · -35% | 109 · -34% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -11% | 98 · -15% | 151 · -12% | 220 · -13% | 249 · -14% | 39 · -18% |
| H6 | 73 · -18% | 127 · -14% | 186 · -8% | 259 · -10% | 288 · -8% | 34 · -12% |
| D | 70 · -0% | 115 · -6% | 180 · -3% | 258 · -7% | 288 · -9% | 34 · -1% |
| L | 70 · +2% | 105 · -11% | 165 · -9% | 238 · -11% | 280 · -13% | 38 · +23% |
| D+conf | 9 · +44%* | 15 · +6%* | 30 · -17% | 49 · -9% | 53 · -3% | 17 · -1%* |
| D+fade | 38 · -26% | 59 · -13% | 84 · -14% | 109 · -18% | 113 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 72 · -18% | 101 · -13% | 154 · -7% | 218 · -4% | 70 · -26% |
| H6 | 26 · -34%* | 82 · -28% | 132 · -19% | 178 · -9% | 245 · -12% | 77 · +4% |
| D | 29 · -41%* | 85 · -21% | 135 · -12% | 189 · -15% | 251 · -8% | 71 · -6% |
| L | 30 · -55% | 88 · -18% | 136 · -9% | 196 · -13% | 253 · -8% | 66 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 51 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 69 · -20% | 88 · -26% | 100 · -20% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.128 (n=149) | +0.011 (n=177) | -0.017 (n=178) | -0.042 (n=167) | -0.171 (n=35) | +0.000 (n=72) |
| spread · B | +0.054 (n=147) | +0.034 (n=176) | +0.006 (n=172) | +0.047 (n=170) | -0.241 (n=29) | +0.015 (n=67) |
| ml · A | -0.000 (n=145) | -0.003 (n=166) | -0.001 (n=171) | -0.000 (n=169) | -0.001 (n=35) | -0.004 (n=80) |
| ml · B | -0.004 (n=151) | -0.001 (n=186) | -0.001 (n=180) | -0.000 (n=165) | -0.001 (n=30) | -0.002 (n=84) |
| total · T | +0.990 (n=101) | +0.295 (n=132) | +0.104 (n=135) | +0.015 (n=136) | -0.087 (n=23) | +0.261 (n=69) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 288 | -0.114 (-0.39) | – | – | – |
| spread · A · D | 322 | -0.079 (-0.32) | – | – | – |
| spread · B · E | 288 | -0.167 (-0.63) | – | – | – |
| spread · B · D | 322 | -0.059 (-0.23) | – | – | – |
| ml · A · E | 288 | – | 0.2236 | 0.2131 | +0.0105 (2.57) |
| ml · A · D | 322 | – | 0.2233 | 0.2126 | +0.0107 (2.43) |
| ml · B · E | 288 | – | 0.2227 | 0.2131 | +0.0096 (2.00) |
| ml · B · D | 322 | – | 0.2223 | 0.2126 | +0.0097 (2.15) |
| total · T · E | 288 | +0.058 (0.18) | – | – | – |
| total · T · D | 322 | -0.341 (-1.25) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._