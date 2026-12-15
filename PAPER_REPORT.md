# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **313** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -1% | 94 · -7% | 146 · -10% | 209 · -17% | 245 · -12% | 36 · -5% |
| H6 | 50 · -13% | 99 · -14% | 172 · -6% | 243 · -10% | 270 · -9% | 43 · -3% |
| D | 58 · -11% | 108 · -12% | 171 · -4% | 230 · -6% | 277 · -6% | 36 · +0% |
| L | 65 · -27% | 115 · -14% | 160 · -2% | 230 · -1% | 265 · -3% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 34 · +36% | 48 · +28% | 62 · +15% | 12 · -4%* |
| D+fade | 33 · -25% | 51 · -18% | 70 · -8% | 83 · -9% | 84 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 58 · -15% | 94 · -9% | 144 · -5% | 216 · -10% | 248 · -6% | 33 · -25% |
| H6 | 72 · -0% | 116 · -5% | 171 · -7% | 242 · -7% | 278 · -8% | 35 · -28% |
| D | 68 · +4% | 115 · -2% | 167 · -2% | 243 · -7% | 286 · -7% | 27 · -22%* |
| L | 63 · -9% | 107 · -1% | 165 · -7% | 218 · -5% | 264 · -8% | 46 · -34% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 47 · -6% | 58 · -4% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 65 · -7% | 86 · -16% | 91 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -25% | 93 · -12% | 140 · -14% | 206 · -11% | 243 · -14% | 38 · +9% |
| H6 | 62 · -27% | 108 · -11% | 161 · -14% | 244 · -7% | 275 · -5% | 38 · -6% |
| D | 62 · -27% | 114 · -18% | 164 · -12% | 241 · -6% | 279 · -5% | 34 · -25% |
| L | 75 · -31% | 112 · -22% | 162 · -9% | 235 · -3% | 271 · -4% | 38 · -7% |
| D+conf | 6 · +31%* | 22 · +45%* | 34 · +39% | 53 · +25% | 64 · +22% | 8 · -67%* |
| D+fade | 42 · -34% | 61 · -29% | 78 · -35% | 104 · -34% | 107 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 58 · -13% | 95 · -18% | 148 · -14% | 216 · -14% | 244 · -14% | 37 · -23% |
| H6 | 71 · -20% | 125 · -15% | 182 · -11% | 253 · -12% | 280 · -9% | 33 · -9% |
| D | 68 · -3% | 112 · -9% | 176 · -4% | 251 · -7% | 280 · -9% | 33 · -4% |
| L | 69 · +2% | 104 · -12% | 162 · -9% | 232 · -10% | 272 · -13% | 37 · +20% |
| D+conf | 9 · +44%* | 15 · +6%* | 30 · -17% | 48 · -10% | 52 · -4% | 17 · -1%* |
| D+fade | 38 · -26% | 58 · -16% | 83 · -17% | 106 · -19% | 110 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 71 · -17% | 100 · -12% | 151 · -5% | 215 · -2% | 66 · -28% |
| H6 | 26 · -34%* | 80 · -31% | 129 · -20% | 173 · -10% | 239 · -12% | 74 · +1% |
| D | 28 · -45%* | 84 · -23% | 132 · -12% | 185 · -15% | 244 · -9% | 69 · -6% |
| L | 30 · -55% | 87 · -19% | 133 · -10% | 190 · -15% | 245 · -9% | 65 · -24% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 51 · +24% | 26 · +17%* |
| D+fade | 19 · -50%* | 47 · -35% | 67 · -20% | 85 · -28% | 96 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.144 (n=146) | +0.017 (n=172) | -0.035 (n=171) | -0.031 (n=160) | -0.118 (n=34) | -0.014 (n=70) |
| spread · B | +0.021 (n=144) | -0.018 (n=171) | -0.036 (n=167) | +0.048 (n=165) | -0.241 (n=29) | +0.000 (n=65) |
| ml · A | -0.001 (n=140) | -0.003 (n=161) | -0.002 (n=164) | -0.000 (n=162) | +0.001 (n=34) | -0.005 (n=78) |
| ml · B | -0.005 (n=148) | -0.002 (n=182) | -0.002 (n=176) | -0.000 (n=162) | -0.001 (n=30) | -0.002 (n=83) |
| total · T | +0.920 (n=100) | +0.287 (n=129) | +0.106 (n=132) | +0.015 (n=133) | -0.087 (n=23) | +0.254 (n=67) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 281 | -0.085 (-0.28) | – | – | – |
| spread · A · D | 313 | -0.063 (-0.24) | – | – | – |
| spread · B · E | 281 | -0.204 (-0.76) | – | – | – |
| spread · B · D | 313 | -0.117 (-0.46) | – | – | – |
| ml · A · E | 281 | – | 0.2238 | 0.2134 | +0.0104 (2.52) |
| ml · A · D | 313 | – | 0.2229 | 0.2128 | +0.0101 (2.32) |
| ml · B · E | 281 | – | 0.2241 | 0.2134 | +0.0107 (2.19) |
| ml · B · D | 313 | – | 0.2232 | 0.2128 | +0.0104 (2.28) |
| total · T · E | 281 | +0.067 (0.21) | – | – | – |
| total · T · D | 313 | -0.353 (-1.28) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._