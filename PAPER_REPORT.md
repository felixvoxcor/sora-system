# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **269** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -2% | 75 · -6% | 119 · -9% | 176 · -19% | 207 · -14% | 33 · -8% |
| H6 | 39 · -13% | 79 · -14% | 140 · -5% | 206 · -8% | 229 · -8% | 40 · -5% |
| D | 48 · -9% | 87 · -11% | 139 · -4% | 195 · -5% | 237 · -5% | 32 · +1% |
| L | 53 · -25% | 92 · -13% | 131 · -1% | 192 · +0% | 226 · -2% | 40 · -28% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 51 · +13% | 12 · -4%* |
| D+fade | 28 · -19%* | 43 · -16% | 59 · -10% | 72 · -10% | 73 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 78 · -12% | 122 · -4% | 185 · -11% | 212 · -8% | 28 · -25%* |
| H6 | 59 · -1% | 97 · -6% | 146 · -8% | 210 · -8% | 241 · -8% | 28 · -38%* |
| D | 54 · +2% | 95 · -4% | 144 · -4% | 210 · -8% | 250 · -7% | 19 · -40%* |
| L | 49 · -11% | 87 · -2% | 136 · -9% | 184 · -5% | 226 · -8% | 40 · -24% |
| D+conf | 6 · -5%* | 15 · -11%* | 23 · -1%* | 40 · -4% | 51 · -3% | 2 · -100%* |
| D+fade | 24 · +3%* | 38 · -5% | 60 · -9% | 77 · -17% | 82 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 75 · -12% | 113 · -12% | 173 · -13% | 208 · -16% | 32 · +14% |
| H6 | 50 · -28% | 92 · -12% | 133 · -14% | 210 · -6% | 234 · -5% | 35 · -3% |
| D | 50 · -28% | 95 · -18% | 138 · -11% | 202 · -5% | 237 · -4% | 32 · -30% |
| L | 62 · -29% | 95 · -18% | 134 · -9% | 197 · -2% | 230 · -4% | 35 · -8% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 53 · -26% | 66 · -35% | 88 · -33% | 90 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 47 · -10% | 80 · -14% | 127 · -12% | 186 · -14% | 209 · -15% | 31 · -25% |
| H6 | 60 · -17% | 106 · -14% | 157 · -9% | 220 · -13% | 243 · -9% | 26 · -24%* |
| D | 54 · +3% | 93 · -6% | 151 · -3% | 220 · -8% | 240 · -8% | 29 · -19%* |
| L | 55 · +10% | 86 · -11% | 136 · -10% | 198 · -11% | 233 · -13% | 32 · +33% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 36 · -26% | 52 · -17% | 76 · -16% | 95 · -19% | 98 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 90 · -11% | 135 · -4% | 188 · +1% | 52 · -30% |
| H6 | 21 · -28%* | 69 · -28% | 109 · -18% | 150 · -7% | 208 · -9% | 61 · -3% |
| D | 22 · -39%* | 73 · -19% | 114 · -11% | 160 · -13% | 211 · -7% | 58 · +2% |
| L | 23 · -50%* | 75 · -16% | 114 · -8% | 164 · -13% | 210 · -6% | 56 · -18% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 23 · +24%* |
| D+fade | 14 · -32%* | 40 · -28% | 58 · -14% | 73 · -21% | 80 · -16% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.202 (n=119) | +0.007 (n=140) | -0.036 (n=139) | -0.038 (n=131) | -0.040 (n=25) | -0.119 (n=59) |
| spread · B | -0.008 (n=122) | -0.007 (n=146) | -0.042 (n=144) | +0.044 (n=136) | -0.174 (n=23) | +0.000 (n=60) |
| ml · A | -0.001 (n=113) | -0.003 (n=133) | -0.002 (n=138) | -0.000 (n=134) | -0.000 (n=28) | -0.005 (n=66) |
| ml · B | -0.006 (n=127) | -0.002 (n=157) | -0.003 (n=151) | -0.001 (n=136) | -0.005 (n=22) | -0.001 (n=76) |
| total · T | +1.044 (n=90) | +0.385 (n=109) | +0.158 (n=114) | +0.026 (n=114) | -0.143 (n=21) | +0.241 (n=58) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 240 | -0.219 (-0.68) | – | – | – |
| spread · A · D | 269 | -0.117 (-0.43) | – | – | – |
| spread · B · E | 240 | -0.361 (-1.25) | – | – | – |
| spread · B · D | 269 | -0.271 (-0.98) | – | – | – |
| ml · A · E | 240 | – | 0.2196 | 0.2095 | +0.0101 (2.36) |
| ml · A · D | 269 | – | 0.2183 | 0.2093 | +0.0090 (1.95) |
| ml · B · E | 240 | – | 0.2183 | 0.2095 | +0.0088 (1.74) |
| ml · B · D | 269 | – | 0.2178 | 0.2093 | +0.0085 (1.81) |
| total · T · E | 240 | +0.235 (0.70) | – | – | – |
| total · T · D | 269 | -0.227 (-0.74) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._