# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **290** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -2% | 84 · -11% | 134 · -12% | 193 · -19% | 227 · -13% | 34 · -5% |
| H6 | 43 · -16% | 89 · -17% | 158 · -7% | 225 · -9% | 250 · -9% | 40 · -5% |
| D | 51 · -14% | 99 · -14% | 157 · -5% | 214 · -6% | 258 · -5% | 32 · +1% |
| L | 59 · -32% | 105 · -15% | 147 · -4% | 212 · -1% | 246 · -3% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 42 · +28% | 55 · +12% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 66 · -8% | 79 · -9% | 80 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · -21% | 86 · -11% | 135 · -5% | 202 · -11% | 231 · -7% | 30 · -24% |
| H6 | 66 · -3% | 105 · -6% | 158 · -7% | 226 · -8% | 259 · -8% | 31 · -31% |
| D | 61 · -0% | 105 · -4% | 156 · -4% | 228 · -7% | 269 · -7% | 21 · -27%* |
| L | 55 · -14% | 97 · -4% | 151 · -10% | 201 · -5% | 245 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 43 · -6% | 54 · -4% | 3 · -36%* |
| D+fade | 26 · +2%* | 41 · -3% | 63 · -7% | 82 · -15% | 87 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -29% | 85 · -17% | 127 · -16% | 191 · -13% | 227 · -16% | 34 · +17% |
| H6 | 56 · -31% | 100 · -15% | 147 · -16% | 227 · -8% | 254 · -5% | 36 · -6% |
| D | 55 · -30% | 105 · -22% | 151 · -13% | 222 · -5% | 258 · -5% | 32 · -30% |
| L | 69 · -33% | 105 · -23% | 149 · -10% | 217 · -3% | 250 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 47 · +17% | 58 · +16% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 94 · -30% | 96 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -14% | 88 · -18% | 139 · -14% | 202 · -13% | 228 · -14% | 33 · -30% |
| H6 | 67 · -20% | 115 · -13% | 168 · -10% | 235 · -11% | 261 · -8% | 29 · -12%* |
| D | 61 · -2% | 102 · -7% | 164 · -3% | 234 · -7% | 259 · -7% | 31 · -10% |
| L | 62 · +4% | 95 · -10% | 149 · -10% | 214 · -9% | 251 · -12% | 35 · +22% |
| D+conf | 4 · +89%* | 10 · +6%* | 25 · -22%* | 42 · -14% | 46 · -7% | 17 · -1%* |
| D+fade | 37 · -28% | 55 · -14% | 79 · -14% | 99 · -16% | 102 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 21 · -18%* | 66 · -16% | 93 · -10% | 140 · -5% | 201 · -1% | 60 · -33% |
| H6 | 23 · -34%* | 75 · -29% | 118 · -19% | 161 · -9% | 222 · -12% | 68 · -2% |
| D | 24 · -44%* | 78 · -19% | 122 · -12% | 171 · -15% | 226 · -9% | 64 · -2% |
| L | 26 · -56%* | 81 · -15% | 122 · -9% | 176 · -14% | 227 · -9% | 60 · -21% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 16 · -40%* | 44 · -30% | 63 · -18% | 81 · -27% | 90 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.157 (n=134) | -0.006 (n=158) | -0.038 (n=157) | -0.027 (n=147) | -0.036 (n=28) | -0.106 (n=66) |
| spread · B | +0.015 (n=135) | +0.000 (n=158) | -0.032 (n=156) | +0.046 (n=151) | -0.160 (n=25) | +0.000 (n=63) |
| ml · A | -0.002 (n=127) | -0.003 (n=147) | -0.002 (n=151) | -0.000 (n=149) | +0.000 (n=30) | -0.005 (n=70) |
| ml · B | -0.006 (n=139) | -0.002 (n=168) | -0.003 (n=164) | -0.000 (n=149) | -0.003 (n=25) | -0.001 (n=79) |
| total · T | +0.957 (n=93) | +0.305 (n=118) | +0.107 (n=122) | +0.025 (n=122) | -0.143 (n=21) | +0.222 (n=63) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 261 | -0.233 (-0.73) | – | – | – |
| spread · A · D | 290 | -0.148 (-0.54) | – | – | – |
| spread · B · E | 261 | -0.281 (-1.01) | – | – | – |
| spread · B · D | 290 | -0.194 (-0.73) | – | – | – |
| ml · A · E | 261 | – | 0.2241 | 0.2127 | +0.0114 (2.73) |
| ml · A · D | 290 | – | 0.2225 | 0.2124 | +0.0101 (2.26) |
| ml · B · E | 261 | – | 0.2236 | 0.2127 | +0.0109 (2.14) |
| ml · B · D | 290 | – | 0.2225 | 0.2124 | +0.0101 (2.13) |
| total · T · E | 261 | +0.098 (0.30) | – | – | – |
| total · T · D | 290 | -0.316 (-1.09) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._