# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **267** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -2% | 74 · -5% | 117 · -9% | 174 · -19% | 205 · -14% | 33 · -8% |
| H6 | 39 · -13% | 78 · -12% | 138 · -5% | 204 · -8% | 227 · -8% | 40 · -5% |
| D | 47 · -7% | 86 · -10% | 137 · -4% | 193 · -5% | 235 · -5% | 32 · +1% |
| L | 52 · -23% | 91 · -12% | 129 · -1% | 190 · +0% | 224 · -2% | 40 · -28% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 51 · +13% | 12 · -4%* |
| D+fade | 27 · -16%* | 42 · -14% | 58 · -9% | 71 · -9% | 72 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 77 · -11% | 121 · -4% | 183 · -11% | 210 · -8% | 28 · -25%* |
| H6 | 59 · -1% | 96 · -5% | 145 · -7% | 208 · -8% | 239 · -8% | 28 · -38%* |
| D | 53 · +4% | 94 · -3% | 143 · -3% | 208 · -8% | 248 · -7% | 19 · -40%* |
| L | 48 · -9% | 86 · -1% | 135 · -9% | 182 · -5% | 224 · -8% | 40 · -24% |
| D+conf | 6 · -5%* | 15 · -11%* | 23 · -1%* | 40 · -4% | 51 · -3% | 2 · -100%* |
| D+fade | 23 · +7%* | 37 · -3% | 59 · -7% | 76 · -15% | 81 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 74 · -11% | 111 · -11% | 171 · -12% | 206 · -15% | 32 · +14% |
| H6 | 50 · -28% | 91 · -11% | 131 · -13% | 208 · -5% | 232 · -4% | 35 · -3% |
| D | 50 · -28% | 93 · -17% | 136 · -10% | 200 · -4% | 235 · -3% | 32 · -30% |
| L | 61 · -28% | 93 · -16% | 132 · -8% | 195 · -1% | 228 · -3% | 35 · -8% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 52 · -25% | 65 · -34% | 87 · -32% | 89 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 47 · -10% | 80 · -14% | 126 · -12% | 184 · -13% | 207 · -14% | 31 · -25% |
| H6 | 60 · -17% | 105 · -13% | 156 · -8% | 218 · -12% | 241 · -8% | 26 · -24%* |
| D | 54 · +3% | 92 · -5% | 150 · -3% | 218 · -7% | 238 · -8% | 29 · -19%* |
| L | 54 · +13% | 85 · -10% | 135 · -9% | 196 · -10% | 231 · -13% | 32 · +33% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 36 · -26% | 51 · -16% | 75 · -15% | 94 · -18% | 97 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 89 · -10% | 134 · -3% | 186 · +1% | 52 · -30% |
| H6 | 21 · -28%* | 68 · -30% | 108 · -19% | 149 · -8% | 206 · -9% | 61 · -3% |
| D | 22 · -39%* | 72 · -20% | 113 · -12% | 159 · -13% | 209 · -7% | 58 · +2% |
| L | 23 · -50%* | 75 · -16% | 113 · -9% | 163 · -13% | 209 · -7% | 55 · -20% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 46 · +29% | 23 · +24%* |
| D+fade | 14 · -32%* | 39 · -31% | 57 · -16% | 72 · -23% | 79 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.222 (n=117) | +0.022 (n=138) | -0.029 (n=137) | -0.047 (n=129) | -0.040 (n=25) | -0.103 (n=58) |
| spread · B | +0.008 (n=121) | +0.007 (n=145) | -0.035 (n=143) | +0.037 (n=135) | -0.174 (n=23) | +0.017 (n=59) |
| ml · A | -0.001 (n=111) | -0.003 (n=131) | -0.002 (n=136) | -0.000 (n=132) | -0.000 (n=28) | -0.004 (n=65) |
| ml · B | -0.006 (n=126) | -0.002 (n=156) | -0.003 (n=150) | -0.001 (n=135) | -0.005 (n=22) | -0.001 (n=75) |
| total · T | +1.000 (n=89) | +0.389 (n=108) | +0.159 (n=113) | +0.027 (n=113) | -0.143 (n=21) | +0.246 (n=57) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 238 | -0.165 (-0.51) | – | – | – |
| spread · A · D | 267 | -0.065 (-0.24) | – | – | – |
| spread · B · E | 238 | -0.309 (-1.07) | – | – | – |
| spread · B · D | 267 | -0.213 (-0.77) | – | – | – |
| ml · A · E | 238 | – | 0.2200 | 0.2102 | +0.0099 (2.28) |
| ml · A · D | 267 | – | 0.2187 | 0.2100 | +0.0087 (1.87) |
| ml · B · E | 238 | – | 0.2186 | 0.2102 | +0.0085 (1.66) |
| ml · B · D | 267 | – | 0.2181 | 0.2100 | +0.0081 (1.71) |
| total · T · E | 238 | +0.247 (0.73) | – | – | – |
| total · T · D | 267 | -0.235 (-0.77) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._