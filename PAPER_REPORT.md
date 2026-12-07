# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **268** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -2% | 74 · -5% | 118 · -8% | 175 · -18% | 206 · -14% | 33 · -8% |
| H6 | 39 · -13% | 78 · -12% | 139 · -4% | 205 · -8% | 228 · -8% | 40 · -5% |
| D | 47 · -7% | 86 · -10% | 138 · -3% | 194 · -5% | 236 · -5% | 32 · +1% |
| L | 52 · -23% | 91 · -12% | 130 · -0% | 191 · +1% | 225 · -2% | 40 · -28% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 51 · +13% | 12 · -4%* |
| D+fade | 27 · -16%* | 42 · -14% | 58 · -9% | 71 · -9% | 72 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 77 · -11% | 121 · -4% | 184 · -11% | 211 · -8% | 28 · -25%* |
| H6 | 59 · -1% | 96 · -5% | 145 · -7% | 209 · -8% | 240 · -8% | 28 · -38%* |
| D | 53 · +4% | 94 · -3% | 143 · -3% | 209 · -7% | 249 · -7% | 19 · -40%* |
| L | 48 · -9% | 86 · -1% | 135 · -9% | 183 · -4% | 225 · -8% | 40 · -24% |
| D+conf | 6 · -5%* | 15 · -11%* | 23 · -1%* | 40 · -4% | 51 · -3% | 2 · -100%* |
| D+fade | 23 · +7%* | 37 · -3% | 59 · -7% | 76 · -15% | 81 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 75 · -12% | 112 · -12% | 172 · -13% | 207 · -16% | 32 · +14% |
| H6 | 50 · -28% | 92 · -12% | 132 · -13% | 209 · -6% | 233 · -4% | 35 · -3% |
| D | 50 · -28% | 94 · -17% | 137 · -11% | 201 · -5% | 236 · -4% | 32 · -30% |
| L | 61 · -28% | 94 · -17% | 133 · -9% | 196 · -2% | 229 · -3% | 35 · -8% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 52 · -25% | 65 · -34% | 87 · -32% | 89 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 47 · -10% | 80 · -14% | 126 · -12% | 185 · -13% | 208 · -15% | 31 · -25% |
| H6 | 60 · -17% | 105 · -13% | 156 · -8% | 219 · -12% | 242 · -9% | 26 · -24%* |
| D | 54 · +3% | 92 · -5% | 150 · -3% | 219 · -7% | 239 · -8% | 29 · -19%* |
| L | 54 · +13% | 85 · -10% | 135 · -9% | 197 · -11% | 232 · -13% | 32 · +33% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 36 · -26% | 51 · -16% | 75 · -15% | 94 · -18% | 97 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 89 · -10% | 134 · -3% | 187 · +2% | 52 · -30% |
| H6 | 21 · -28%* | 69 · -28% | 109 · -18% | 150 · -7% | 207 · -9% | 61 · -3% |
| D | 22 · -39%* | 73 · -19% | 114 · -11% | 160 · -13% | 210 · -6% | 58 · +2% |
| L | 23 · -50%* | 75 · -16% | 114 · -8% | 164 · -13% | 210 · -6% | 55 · -20% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 46 · +29% | 23 · +24%* |
| D+fade | 14 · -32%* | 40 · -28% | 58 · -14% | 73 · -21% | 80 · -16% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.220 (n=118) | +0.022 (n=139) | -0.029 (n=138) | -0.046 (n=130) | -0.040 (n=25) | -0.103 (n=58) |
| spread · B | +0.008 (n=121) | +0.007 (n=145) | -0.035 (n=143) | +0.037 (n=135) | -0.174 (n=23) | +0.017 (n=59) |
| ml · A | -0.001 (n=112) | -0.003 (n=132) | -0.002 (n=137) | -0.000 (n=133) | -0.000 (n=28) | -0.004 (n=65) |
| ml · B | -0.006 (n=126) | -0.002 (n=156) | -0.003 (n=150) | -0.001 (n=135) | -0.005 (n=22) | -0.001 (n=75) |
| total · T | +1.000 (n=89) | +0.385 (n=109) | +0.158 (n=114) | +0.026 (n=114) | -0.143 (n=21) | +0.241 (n=58) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 239 | -0.162 (-0.50) | – | – | – |
| spread · A · D | 268 | -0.062 (-0.23) | – | – | – |
| spread · B · E | 239 | -0.308 (-1.07) | – | – | – |
| spread · B · D | 268 | -0.211 (-0.77) | – | – | – |
| ml · A · E | 239 | – | 0.2193 | 0.2094 | +0.0099 (2.30) |
| ml · A · D | 268 | – | 0.2180 | 0.2093 | +0.0087 (1.89) |
| ml · B · E | 239 | – | 0.2178 | 0.2094 | +0.0084 (1.67) |
| ml · B · D | 268 | – | 0.2174 | 0.2093 | +0.0081 (1.72) |
| total · T · E | 239 | +0.252 (0.75) | – | – | – |
| total · T · D | 268 | -0.219 (-0.72) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._