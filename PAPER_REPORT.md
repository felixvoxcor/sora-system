# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **315** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -3% | 96 · -9% | 148 · -11% | 211 · -18% | 247 · -13% | 36 · -5% |
| H6 | 51 · -15% | 100 · -15% | 174 · -7% | 245 · -11% | 272 · -10% | 43 · -3% |
| D | 59 · -13% | 109 · -13% | 173 · -5% | 232 · -7% | 279 · -6% | 36 · +0% |
| L | 66 · -28% | 117 · -15% | 162 · -4% | 232 · -2% | 267 · -4% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 35 · +32% | 49 · +26% | 63 · +13% | 12 · -4%* |
| D+fade | 34 · -27% | 52 · -20% | 71 · -9% | 84 · -10% | 85 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 58 · -15% | 94 · -9% | 144 · -5% | 217 · -10% | 250 · -6% | 33 · -25% |
| H6 | 72 · -0% | 116 · -5% | 171 · -7% | 244 · -7% | 280 · -8% | 35 · -28% |
| D | 68 · +4% | 115 · -2% | 168 · -3% | 245 · -7% | 288 · -7% | 27 · -22%* |
| L | 63 · -9% | 107 · -1% | 166 · -7% | 220 · -5% | 266 · -8% | 46 · -34% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 47 · -6% | 58 · -4% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 66 · -8% | 88 · -16% | 93 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · -26% | 95 · -12% | 142 · -14% | 208 · -12% | 245 · -14% | 38 · +9% |
| H6 | 63 · -28% | 109 · -12% | 163 · -14% | 246 · -7% | 277 · -5% | 38 · -6% |
| D | 63 · -28% | 115 · -19% | 166 · -12% | 243 · -7% | 281 · -5% | 34 · -25% |
| L | 76 · -32% | 114 · -22% | 164 · -10% | 237 · -4% | 273 · -4% | 38 · -7% |
| D+conf | 6 · +31%* | 22 · +45%* | 35 · +40% | 54 · +25% | 65 · +22% | 8 · -67%* |
| D+fade | 43 · -35% | 62 · -30% | 79 · -36% | 105 · -34% | 108 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 58 · -13% | 95 · -18% | 148 · -14% | 217 · -14% | 246 · -15% | 37 · -23% |
| H6 | 71 · -20% | 125 · -15% | 182 · -11% | 254 · -12% | 282 · -10% | 33 · -9% |
| D | 68 · -3% | 112 · -9% | 176 · -4% | 253 · -8% | 282 · -9% | 33 · -4% |
| L | 69 · +2% | 104 · -12% | 162 · -9% | 234 · -11% | 274 · -14% | 37 · +20% |
| D+conf | 9 · +44%* | 15 · +6%* | 30 · -17% | 48 · -10% | 52 · -4% | 17 · -1%* |
| D+fade | 38 · -26% | 58 · -16% | 83 · -17% | 108 · -20% | 112 · -23% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 71 · -17% | 100 · -12% | 153 · -7% | 217 · -3% | 66 · -28% |
| H6 | 26 · -34%* | 81 · -29% | 130 · -19% | 174 · -9% | 240 · -12% | 75 · +2% |
| D | 29 · -41%* | 85 · -21% | 133 · -11% | 186 · -15% | 246 · -8% | 69 · -6% |
| L | 30 · -55% | 88 · -18% | 134 · -9% | 192 · -14% | 247 · -8% | 65 · -24% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 51 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 68 · -19% | 86 · -27% | 97 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.135 (n=148) | +0.006 (n=174) | -0.040 (n=173) | -0.031 (n=162) | -0.171 (n=35) | +0.000 (n=71) |
| spread · B | +0.021 (n=144) | -0.018 (n=171) | -0.030 (n=168) | +0.054 (n=166) | -0.241 (n=29) | +0.015 (n=66) |
| ml · A | -0.001 (n=142) | -0.003 (n=163) | -0.002 (n=166) | -0.000 (n=164) | -0.001 (n=35) | -0.004 (n=79) |
| ml · B | -0.005 (n=148) | -0.002 (n=182) | -0.002 (n=176) | -0.000 (n=162) | -0.001 (n=30) | -0.002 (n=83) |
| total · T | +0.920 (n=100) | +0.285 (n=130) | +0.113 (n=133) | +0.015 (n=134) | -0.087 (n=23) | +0.265 (n=68) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 283 | -0.102 (-0.34) | – | – | – |
| spread · A · D | 315 | -0.078 (-0.30) | – | – | – |
| spread · B · E | 283 | -0.206 (-0.77) | – | – | – |
| spread · B · D | 315 | -0.120 (-0.47) | – | – | – |
| ml · A · E | 283 | – | 0.2239 | 0.2131 | +0.0108 (2.60) |
| ml · A · D | 315 | – | 0.2230 | 0.2124 | +0.0106 (2.42) |
| ml · B · E | 283 | – | 0.2239 | 0.2131 | +0.0108 (2.22) |
| ml · B · D | 315 | – | 0.2230 | 0.2124 | +0.0106 (2.34) |
| total · T · E | 283 | +0.063 (0.20) | – | – | – |
| total · T · D | 315 | -0.339 (-1.24) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._