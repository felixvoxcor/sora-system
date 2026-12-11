# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **281** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · +0% | 80 · -7% | 128 · -9% | 185 · -18% | 218 · -13% | 34 · -5% |
| H6 | 42 · -14% | 85 · -13% | 150 · -5% | 216 · -8% | 241 · -8% | 40 · -5% |
| D | 50 · -13% | 95 · -10% | 149 · -4% | 205 · -5% | 249 · -4% | 32 · +1% |
| L | 57 · -30% | 100 · -12% | 140 · -2% | 203 · +0% | 237 · -2% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 41 · +31% | 54 · +14% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 64 · -11% | 77 · -11% | 78 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -20% | 83 · -10% | 128 · -5% | 194 · -10% | 223 · -7% | 29 · -28%* |
| H6 | 63 · -1% | 102 · -5% | 152 · -6% | 219 · -8% | 251 · -7% | 30 · -36% |
| D | 58 · +2% | 101 · -4% | 151 · -3% | 221 · -7% | 261 · -7% | 20 · -33%* |
| L | 52 · -12% | 93 · -4% | 144 · -9% | 194 · -5% | 236 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 42 · -4% | 53 · -3% | 3 · -36%* |
| D+fade | 25 · -1%* | 39 · -8% | 61 · -10% | 80 · -17% | 85 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -26% | 81 · -13% | 122 · -13% | 184 · -11% | 219 · -14% | 33 · +15% |
| H6 | 54 · -28% | 98 · -13% | 142 · -14% | 220 · -6% | 245 · -4% | 36 · -6% |
| D | 53 · -28% | 102 · -20% | 147 · -11% | 213 · -4% | 249 · -4% | 32 · -30% |
| L | 67 · -31% | 101 · -20% | 143 · -9% | 208 · -1% | 241 · -3% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 29 · +35%* | 45 · +22% | 56 · +20% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 92 · -31% | 94 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · -13% | 84 · -16% | 132 · -14% | 195 · -13% | 219 · -15% | 33 · -30% |
| H6 | 64 · -19% | 111 · -16% | 162 · -11% | 228 · -12% | 253 · -9% | 28 · -13%* |
| D | 58 · -1% | 98 · -9% | 158 · -4% | 227 · -8% | 251 · -8% | 30 · -13% |
| L | 59 · +6% | 91 · -14% | 143 · -11% | 207 · -10% | 243 · -13% | 34 · +26% |
| D+conf | 4 · +89%* | 10 · +6%* | 24 · -19%* | 41 · -12% | 45 · -5% | 16 · -6%* |
| D+fade | 37 · -28% | 54 · -20% | 78 · -19% | 97 · -21% | 100 · -23% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 91 · -10% | 137 · -4% | 195 · +1% | 57 · -30% |
| H6 | 22 · -31%* | 73 · -30% | 115 · -19% | 157 · -8% | 217 · -10% | 64 · -4% |
| D | 23 · -42%* | 76 · -19% | 120 · -12% | 166 · -14% | 220 · -7% | 61 · -3% |
| L | 25 · -54%* | 79 · -16% | 120 · -10% | 172 · -13% | 220 · -7% | 58 · -21% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 15 · -37%* | 43 · -29% | 62 · -17% | 77 · -23% | 86 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 129. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.164 (n=128) | -0.007 (n=150) | -0.040 (n=149) | -0.036 (n=140) | -0.036 (n=28) | -0.125 (n=64) |
| spread · B | +0.008 (n=128) | +0.007 (n=152) | -0.033 (n=151) | +0.042 (n=144) | -0.160 (n=25) | +0.000 (n=61) |
| ml · A | -0.002 (n=122) | -0.003 (n=142) | -0.002 (n=147) | -0.000 (n=143) | +0.001 (n=29) | -0.005 (n=70) |
| ml · B | -0.006 (n=132) | -0.002 (n=162) | -0.002 (n=158) | -0.001 (n=143) | -0.003 (n=24) | -0.001 (n=78) |
| total · T | +1.011 (n=91) | +0.322 (n=115) | +0.117 (n=120) | +0.025 (n=120) | -0.143 (n=21) | +0.242 (n=62) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 252 | -0.136 (-0.43) | – | – | – |
| spread · A · D | 281 | -0.075 (-0.27) | – | – | – |
| spread · B · E | 252 | -0.217 (-0.77) | – | – | – |
| spread · B · D | 281 | -0.159 (-0.59) | – | – | – |
| ml · A · E | 252 | – | 0.2212 | 0.2110 | +0.0102 (2.40) |
| ml · A · D | 281 | – | 0.2198 | 0.2106 | +0.0092 (2.02) |
| ml · B · E | 252 | – | 0.2210 | 0.2110 | +0.0100 (1.99) |
| ml · B · D | 281 | – | 0.2203 | 0.2106 | +0.0097 (2.06) |
| total · T · E | 252 | +0.234 (0.70) | – | – | – |
| total · T · D | 281 | -0.230 (-0.78) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._