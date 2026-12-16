# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **314** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -1% | 95 · -8% | 147 · -10% | 210 · -17% | 246 · -12% | 36 · -5% |
| H6 | 50 · -13% | 99 · -14% | 173 · -7% | 244 · -10% | 271 · -9% | 43 · -3% |
| D | 58 · -11% | 108 · -12% | 172 · -5% | 231 · -7% | 278 · -6% | 36 · +0% |
| L | 65 · -27% | 116 · -15% | 161 · -3% | 231 · -2% | 266 · -3% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 35 · +32% | 49 · +26% | 63 · +13% | 12 · -4%* |
| D+fade | 33 · -25% | 51 · -18% | 70 · -8% | 83 · -9% | 84 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 58 · -15% | 94 · -9% | 144 · -5% | 216 · -10% | 249 · -6% | 33 · -25% |
| H6 | 72 · -0% | 116 · -5% | 171 · -7% | 243 · -7% | 279 · -7% | 35 · -28% |
| D | 68 · +4% | 115 · -2% | 167 · -2% | 244 · -6% | 287 · -7% | 27 · -22%* |
| L | 63 · -9% | 107 · -1% | 165 · -7% | 219 · -5% | 265 · -8% | 46 · -34% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 47 · -6% | 58 · -4% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 65 · -7% | 87 · -15% | 92 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -25% | 94 · -11% | 141 · -14% | 207 · -11% | 244 · -14% | 38 · +9% |
| H6 | 62 · -27% | 108 · -11% | 162 · -13% | 245 · -7% | 276 · -5% | 38 · -6% |
| D | 62 · -27% | 114 · -18% | 165 · -12% | 242 · -6% | 280 · -5% | 34 · -25% |
| L | 75 · -31% | 113 · -21% | 163 · -9% | 236 · -3% | 272 · -4% | 38 · -7% |
| D+conf | 6 · +31%* | 22 · +45%* | 35 · +40% | 54 · +25% | 65 · +22% | 8 · -67%* |
| D+fade | 42 · -34% | 61 · -29% | 78 · -35% | 104 · -34% | 107 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 58 · -13% | 95 · -18% | 148 · -14% | 216 · -14% | 245 · -15% | 37 · -23% |
| H6 | 71 · -20% | 125 · -15% | 182 · -11% | 253 · -12% | 281 · -9% | 33 · -9% |
| D | 68 · -3% | 112 · -9% | 176 · -4% | 252 · -8% | 281 · -9% | 33 · -4% |
| L | 69 · +2% | 104 · -12% | 162 · -9% | 233 · -10% | 273 · -13% | 37 · +20% |
| D+conf | 9 · +44%* | 15 · +6%* | 30 · -17% | 48 · -10% | 52 · -4% | 17 · -1%* |
| D+fade | 38 · -26% | 58 · -16% | 83 · -17% | 107 · -19% | 111 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 71 · -17% | 100 · -12% | 152 · -6% | 216 · -3% | 66 · -28% |
| H6 | 26 · -34%* | 80 · -31% | 129 · -20% | 173 · -10% | 239 · -12% | 75 · +2% |
| D | 28 · -45%* | 84 · -23% | 132 · -12% | 185 · -15% | 245 · -9% | 69 · -6% |
| L | 30 · -55% | 87 · -19% | 133 · -10% | 191 · -14% | 246 · -8% | 65 · -24% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 51 · +24% | 26 · +17%* |
| D+fade | 19 · -50%* | 47 · -35% | 67 · -20% | 85 · -28% | 96 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.136 (n=147) | +0.006 (n=173) | -0.047 (n=172) | -0.037 (n=161) | -0.171 (n=35) | -0.014 (n=70) |
| spread · B | +0.021 (n=144) | -0.018 (n=171) | -0.036 (n=167) | +0.048 (n=165) | -0.241 (n=29) | +0.000 (n=65) |
| ml · A | -0.001 (n=141) | -0.003 (n=162) | -0.002 (n=165) | -0.000 (n=163) | -0.001 (n=35) | -0.005 (n=78) |
| ml · B | -0.005 (n=148) | -0.002 (n=182) | -0.002 (n=176) | -0.000 (n=162) | -0.001 (n=30) | -0.002 (n=83) |
| total · T | +0.920 (n=100) | +0.287 (n=129) | +0.106 (n=132) | +0.015 (n=133) | -0.087 (n=23) | +0.254 (n=67) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 282 | -0.086 (-0.29) | – | – | – |
| spread · A · D | 314 | -0.064 (-0.25) | – | – | – |
| spread · B · E | 282 | -0.204 (-0.76) | – | – | – |
| spread · B · D | 314 | -0.117 (-0.46) | – | – | – |
| ml · A · E | 282 | – | 0.2233 | 0.2131 | +0.0102 (2.47) |
| ml · A · D | 314 | – | 0.2224 | 0.2125 | +0.0099 (2.29) |
| ml · B · E | 282 | – | 0.2238 | 0.2131 | +0.0107 (2.20) |
| ml · B · D | 314 | – | 0.2230 | 0.2125 | +0.0105 (2.30) |
| total · T · E | 282 | +0.064 (0.20) | – | – | – |
| total · T · D | 314 | -0.351 (-1.27) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._