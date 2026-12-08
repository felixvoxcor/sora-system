# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **270** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -2% | 75 · -6% | 119 · -9% | 176 · -19% | 208 · -14% | 33 · -8% |
| H6 | 39 · -13% | 79 · -14% | 140 · -5% | 206 · -8% | 230 · -8% | 40 · -5% |
| D | 48 · -9% | 87 · -11% | 139 · -4% | 195 · -5% | 238 · -5% | 32 · +1% |
| L | 53 · -25% | 92 · -13% | 131 · -1% | 192 · +0% | 226 · -2% | 41 · -25% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 51 · +13% | 12 · -4%* |
| D+fade | 28 · -19%* | 43 · -16% | 59 · -10% | 72 · -10% | 73 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 79 · -10% | 123 · -4% | 186 · -11% | 213 · -8% | 28 · -25%* |
| H6 | 59 · -1% | 98 · -5% | 147 · -7% | 211 · -8% | 242 · -8% | 28 · -38%* |
| D | 54 · +2% | 96 · -3% | 145 · -3% | 211 · -7% | 251 · -7% | 19 · -40%* |
| L | 49 · -11% | 88 · -3% | 137 · -10% | 185 · -5% | 227 · -9% | 40 · -24% |
| D+conf | 6 · -5%* | 15 · -11%* | 23 · -1%* | 40 · -4% | 51 · -3% | 2 · -100%* |
| D+fade | 24 · +3%* | 38 · -5% | 60 · -9% | 77 · -17% | 82 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 75 · -12% | 113 · -12% | 173 · -13% | 208 · -16% | 33 · +15% |
| H6 | 50 · -28% | 92 · -12% | 133 · -14% | 210 · -6% | 234 · -5% | 36 · -6% |
| D | 50 · -28% | 95 · -18% | 138 · -11% | 202 · -5% | 238 · -5% | 32 · -30% |
| L | 62 · -29% | 95 · -18% | 134 · -9% | 197 · -2% | 230 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 53 · -26% | 66 · -35% | 88 · -33% | 90 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 47 · -10% | 80 · -14% | 128 · -13% | 187 · -14% | 210 · -16% | 31 · -25% |
| H6 | 60 · -17% | 107 · -15% | 158 · -10% | 221 · -13% | 244 · -9% | 26 · -24%* |
| D | 54 · +3% | 94 · -7% | 152 · -4% | 221 · -8% | 241 · -9% | 29 · -19%* |
| L | 55 · +10% | 87 · -12% | 137 · -11% | 199 · -12% | 234 · -14% | 32 · +33% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 36 · -26% | 53 · -19% | 77 · -18% | 96 · -20% | 99 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 90 · -11% | 135 · -4% | 189 · +2% | 52 · -30% |
| H6 | 21 · -28%* | 69 · -28% | 110 · -17% | 151 · -7% | 209 · -9% | 61 · -3% |
| D | 22 · -39%* | 74 · -17% | 115 · -10% | 161 · -12% | 212 · -6% | 58 · +2% |
| L | 23 · -50%* | 76 · -15% | 115 · -7% | 165 · -12% | 211 · -6% | 56 · -18% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 23 · +24%* |
| D+fade | 14 · -32%* | 41 · -25% | 59 · -12% | 74 · -20% | 81 · -15% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.202 (n=119) | +0.007 (n=140) | -0.036 (n=139) | -0.038 (n=131) | -0.040 (n=25) | -0.119 (n=59) |
| spread · B | +0.000 (n=123) | +0.000 (n=147) | -0.034 (n=145) | +0.044 (n=137) | -0.174 (n=23) | +0.000 (n=60) |
| ml · A | -0.001 (n=113) | -0.003 (n=133) | -0.002 (n=138) | -0.000 (n=134) | -0.000 (n=28) | -0.005 (n=66) |
| ml · B | -0.006 (n=128) | -0.002 (n=158) | -0.003 (n=152) | -0.001 (n=137) | -0.005 (n=22) | -0.001 (n=77) |
| total · T | +1.044 (n=90) | +0.373 (n=110) | +0.157 (n=115) | +0.026 (n=115) | -0.143 (n=21) | +0.237 (n=59) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 241 | -0.219 (-0.68) | – | – | – |
| spread · A · D | 270 | -0.117 (-0.43) | – | – | – |
| spread · B · E | 241 | -0.358 (-1.25) | – | – | – |
| spread · B · D | 270 | -0.267 (-0.98) | – | – | – |
| ml · A · E | 241 | – | 0.2192 | 0.2091 | +0.0100 (2.35) |
| ml · A · D | 270 | – | 0.2180 | 0.2089 | +0.0091 (1.97) |
| ml · B · E | 241 | – | 0.2181 | 0.2091 | +0.0090 (1.78) |
| ml · B · D | 270 | – | 0.2177 | 0.2089 | +0.0088 (1.87) |
| total · T · E | 241 | +0.247 (0.73) | – | – | – |
| total · T · D | 270 | -0.200 (-0.66) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._