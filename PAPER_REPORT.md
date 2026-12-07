# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **265** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -2% | 73 · -3% | 115 · -7% | 172 · -18% | 203 · -13% | 33 · -8% |
| H6 | 39 · -13% | 78 · -12% | 137 · -4% | 202 · -9% | 225 · -9% | 40 · -5% |
| D | 47 · -7% | 85 · -8% | 136 · -3% | 191 · -5% | 233 · -5% | 32 · +1% |
| L | 51 · -22% | 90 · -11% | 128 · -0% | 188 · +0% | 222 · -2% | 40 · -28% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 51 · +13% | 12 · -4%* |
| D+fade | 27 · -16%* | 42 · -14% | 58 · -9% | 71 · -9% | 72 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 76 · -12% | 120 · -5% | 182 · -12% | 209 · -9% | 27 · -30%* |
| H6 | 58 · -2% | 95 · -6% | 143 · -8% | 206 · -9% | 237 · -9% | 28 · -38%* |
| D | 52 · +2% | 93 · -4% | 142 · -4% | 206 · -8% | 246 · -8% | 19 · -40%* |
| L | 47 · -11% | 85 · -2% | 133 · -10% | 180 · -6% | 222 · -9% | 40 · -24% |
| D+conf | 6 · -5%* | 15 · -11%* | 23 · -1%* | 40 · -4% | 51 · -3% | 2 · -100%* |
| D+fade | 22 · +3%* | 36 · -5% | 58 · -9% | 75 · -17% | 80 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 73 · -11% | 110 · -11% | 169 · -12% | 204 · -15% | 32 · +14% |
| H6 | 50 · -28% | 91 · -11% | 130 · -13% | 206 · -6% | 230 · -5% | 35 · -3% |
| D | 50 · -28% | 92 · -17% | 135 · -10% | 198 · -5% | 233 · -4% | 32 · -30% |
| L | 60 · -29% | 92 · -17% | 131 · -8% | 193 · -2% | 226 · -4% | 35 · -8% |
| D+conf | 4 · -5%* | 17 · +20%* | 27 · +33%* | 42 · +23% | 53 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 52 · -25% | 65 · -34% | 87 · -32% | 89 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -12% | 79 · -15% | 125 · -12% | 183 · -13% | 206 · -15% | 30 · -23% |
| H6 | 59 · -19% | 103 · -13% | 154 · -9% | 216 · -12% | 239 · -8% | 26 · -24%* |
| D | 53 · +1% | 91 · -7% | 148 · -3% | 216 · -7% | 236 · -8% | 29 · -19%* |
| L | 53 · +11% | 83 · -10% | 133 · -10% | 194 · -10% | 229 · -13% | 32 · +33% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 35 · -29% | 50 · -18% | 73 · -16% | 92 · -19% | 95 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 88 · -9% | 132 · -3% | 184 · +2% | 52 · -30% |
| H6 | 21 · -28%* | 68 · -30% | 107 · -18% | 147 · -7% | 204 · -8% | 61 · -3% |
| D | 22 · -39%* | 72 · -20% | 112 · -11% | 158 · -13% | 207 · -6% | 58 · +2% |
| L | 23 · -50%* | 75 · -16% | 113 · -9% | 162 · -13% | 207 · -6% | 55 · -20% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 46 · +29% | 23 · +24%* |
| D+fade | 14 · -32%* | 39 · -31% | 57 · -16% | 72 · -23% | 79 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.209 (n=115) | +0.044 (n=137) | -0.015 (n=136) | -0.039 (n=128) | -0.040 (n=25) | -0.103 (n=58) |
| spread · B | +0.042 (n=120) | -0.014 (n=143) | -0.035 (n=142) | +0.030 (n=133) | -0.174 (n=23) | +0.017 (n=58) |
| ml · A | -0.000 (n=110) | -0.002 (n=130) | -0.001 (n=135) | -0.000 (n=131) | +0.002 (n=27) | -0.004 (n=65) |
| ml · B | -0.005 (n=125) | -0.002 (n=154) | -0.003 (n=148) | -0.001 (n=133) | -0.005 (n=22) | -0.002 (n=73) |
| total · T | +0.989 (n=88) | +0.374 (n=107) | +0.143 (n=112) | +0.027 (n=113) | -0.143 (n=21) | +0.246 (n=57) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 236 | -0.155 (-0.47) | – | – | – |
| spread · A · D | 265 | -0.065 (-0.23) | – | – | – |
| spread · B · E | 236 | -0.316 (-1.09) | – | – | – |
| spread · B · D | 265 | -0.248 (-0.88) | – | – | – |
| ml · A · E | 236 | – | 0.2207 | 0.2108 | +0.0099 (2.28) |
| ml · A · D | 265 | – | 0.2193 | 0.2103 | +0.0090 (1.92) |
| ml · B · E | 236 | – | 0.2196 | 0.2108 | +0.0089 (1.74) |
| ml · B · D | 265 | – | 0.2189 | 0.2103 | +0.0086 (1.83) |
| total · T · E | 236 | +0.248 (0.73) | – | – | – |
| total · T · D | 265 | -0.227 (-0.74) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._