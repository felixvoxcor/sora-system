# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **319** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -3% | 96 · -9% | 148 · -11% | 213 · -18% | 249 · -13% | 37 · -2% |
| H6 | 51 · -15% | 100 · -15% | 175 · -8% | 247 · -11% | 275 · -11% | 44 · -5% |
| D | 60 · -14% | 110 · -14% | 175 · -6% | 235 · -8% | 283 · -8% | 36 · +0% |
| L | 67 · -29% | 119 · -17% | 164 · -5% | 236 · -4% | 271 · -5% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 35 · +32% | 49 · +26% | 63 · +13% | 12 · -4%* |
| D+fade | 34 · -27% | 52 · -20% | 71 · -9% | 84 · -10% | 85 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 59 · -13% | 96 · -7% | 146 · -3% | 219 · -9% | 253 · -6% | 33 · -25% |
| H6 | 72 · -0% | 117 · -4% | 174 · -5% | 248 · -6% | 284 · -7% | 35 · -28% |
| D | 68 · +4% | 116 · -2% | 169 · -2% | 248 · -6% | 292 · -7% | 27 · -22%* |
| L | 63 · -9% | 108 · +0% | 168 · -7% | 223 · -5% | 270 · -8% | 46 · -34% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 48 · -4% | 59 · -3% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 66 · -8% | 89 · -17% | 94 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · -26% | 95 · -12% | 144 · -14% | 210 · -12% | 248 · -14% | 38 · +9% |
| H6 | 63 · -28% | 110 · -13% | 164 · -14% | 248 · -8% | 280 · -6% | 39 · -9% |
| D | 64 · -29% | 116 · -20% | 168 · -13% | 246 · -8% | 285 · -7% | 34 · -25% |
| L | 77 · -33% | 116 · -23% | 166 · -11% | 240 · -5% | 277 · -6% | 38 · -7% |
| D+conf | 6 · +31%* | 22 · +45%* | 35 · +40% | 55 · +23% | 66 · +21% | 8 · -67%* |
| D+fade | 43 · -35% | 62 · -30% | 79 · -36% | 105 · -34% | 108 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 59 · -11% | 97 · -15% | 150 · -12% | 219 · -13% | 248 · -14% | 38 · -20% |
| H6 | 71 · -20% | 125 · -15% | 184 · -9% | 257 · -10% | 286 · -9% | 33 · -9% |
| D | 68 · -3% | 113 · -7% | 177 · -3% | 255 · -7% | 285 · -9% | 34 · -1% |
| L | 69 · +2% | 104 · -12% | 163 · -8% | 236 · -10% | 277 · -13% | 38 · +23% |
| D+conf | 9 · +44%* | 15 · +6%* | 30 · -17% | 49 · -9% | 53 · -3% | 17 · -1%* |
| D+fade | 38 · -26% | 59 · -13% | 84 · -14% | 109 · -18% | 113 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 72 · -18% | 101 · -13% | 154 · -7% | 218 · -4% | 68 · -27% |
| H6 | 26 · -34%* | 82 · -28% | 131 · -19% | 177 · -8% | 244 · -12% | 75 · +2% |
| D | 29 · -41%* | 85 · -21% | 134 · -12% | 188 · -15% | 249 · -8% | 70 · -5% |
| L | 30 · -55% | 88 · -18% | 136 · -9% | 194 · -13% | 250 · -8% | 66 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 51 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 69 · -20% | 88 · -26% | 99 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.135 (n=148) | -0.006 (n=175) | -0.051 (n=175) | -0.037 (n=164) | -0.171 (n=35) | +0.000 (n=71) |
| spread · B | +0.062 (n=146) | +0.017 (n=174) | -0.030 (n=169) | +0.054 (n=168) | -0.241 (n=29) | +0.015 (n=66) |
| ml · A | -0.000 (n=144) | -0.003 (n=164) | -0.002 (n=168) | -0.000 (n=166) | -0.001 (n=35) | -0.004 (n=79) |
| ml · B | -0.004 (n=150) | -0.002 (n=184) | -0.002 (n=177) | -0.000 (n=163) | -0.001 (n=30) | -0.002 (n=84) |
| total · T | +0.990 (n=101) | +0.305 (n=131) | +0.112 (n=134) | +0.015 (n=136) | -0.087 (n=23) | +0.261 (n=69) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 286 | -0.104 (-0.35) | – | – | – |
| spread · A · D | 319 | -0.138 (-0.54) | – | – | – |
| spread · B · E | 286 | -0.156 (-0.58) | – | – | – |
| spread · B · D | 319 | -0.088 (-0.34) | – | – | – |
| ml · A · E | 286 | – | 0.2244 | 0.2138 | +0.0106 (2.57) |
| ml · A · D | 319 | – | 0.2243 | 0.2129 | +0.0114 (2.62) |
| ml · B · E | 286 | – | 0.2236 | 0.2138 | +0.0098 (2.02) |
| ml · B · D | 319 | – | 0.2230 | 0.2129 | +0.0101 (2.24) |
| total · T · E | 286 | +0.055 (0.18) | – | – | – |
| total · T · D | 319 | -0.330 (-1.21) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._