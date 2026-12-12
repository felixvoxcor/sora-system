# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **288** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -2% | 84 · -11% | 133 · -12% | 192 · -19% | 225 · -14% | 34 · -5% |
| H6 | 43 · -16% | 89 · -17% | 156 · -7% | 223 · -9% | 248 · -9% | 40 · -5% |
| D | 51 · -14% | 99 · -14% | 155 · -5% | 212 · -7% | 256 · -5% | 32 · +1% |
| L | 59 · -32% | 104 · -16% | 145 · -4% | 210 · -1% | 244 · -3% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 42 · +28% | 55 · +12% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 66 · -8% | 79 · -9% | 80 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · -21% | 86 · -11% | 134 · -6% | 200 · -11% | 229 · -7% | 30 · -24% |
| H6 | 66 · -3% | 105 · -6% | 158 · -7% | 225 · -9% | 257 · -8% | 31 · -31% |
| D | 61 · -0% | 105 · -4% | 156 · -4% | 227 · -8% | 267 · -7% | 21 · -27%* |
| L | 55 · -14% | 97 · -4% | 150 · -10% | 200 · -6% | 243 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 43 · -6% | 54 · -4% | 3 · -36%* |
| D+fade | 26 · +2%* | 41 · -3% | 63 · -7% | 82 · -15% | 87 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -29% | 85 · -17% | 127 · -16% | 190 · -13% | 225 · -16% | 34 · +17% |
| H6 | 56 · -31% | 100 · -15% | 147 · -16% | 226 · -8% | 252 · -5% | 36 · -6% |
| D | 55 · -30% | 105 · -22% | 151 · -13% | 220 · -5% | 256 · -5% | 32 · -30% |
| L | 69 · -33% | 105 · -23% | 148 · -10% | 215 · -2% | 248 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 47 · +17% | 58 · +16% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 93 · -29% | 95 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -14% | 88 · -18% | 138 · -14% | 201 · -13% | 226 · -14% | 33 · -30% |
| H6 | 67 · -20% | 115 · -13% | 168 · -10% | 235 · -11% | 260 · -9% | 28 · -13%* |
| D | 61 · -2% | 102 · -7% | 164 · -3% | 234 · -7% | 258 · -8% | 30 · -13% |
| L | 62 · +4% | 95 · -10% | 149 · -10% | 214 · -9% | 250 · -12% | 34 · +26% |
| D+conf | 4 · +89%* | 10 · +6%* | 25 · -22%* | 42 · -14% | 46 · -7% | 16 · -6%* |
| D+fade | 37 · -28% | 55 · -14% | 79 · -14% | 99 · -16% | 102 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 21 · -18%* | 66 · -16% | 93 · -10% | 139 · -4% | 199 · -0% | 60 · -33% |
| H6 | 23 · -34%* | 75 · -29% | 118 · -19% | 160 · -8% | 221 · -11% | 67 · -0% |
| D | 24 · -44%* | 78 · -19% | 122 · -12% | 170 · -15% | 224 · -8% | 64 · -2% |
| L | 26 · -56%* | 81 · -15% | 122 · -9% | 175 · -14% | 225 · -8% | 60 · -21% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 16 · -40%* | 44 · -30% | 63 · -18% | 80 · -26% | 89 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.165 (n=133) | +0.000 (n=156) | -0.032 (n=155) | -0.028 (n=145) | -0.036 (n=28) | -0.106 (n=66) |
| spread · B | -0.007 (n=134) | +0.000 (n=158) | -0.032 (n=156) | +0.047 (n=150) | -0.160 (n=25) | +0.000 (n=63) |
| ml · A | -0.002 (n=127) | -0.003 (n=147) | -0.002 (n=151) | -0.000 (n=148) | +0.000 (n=30) | -0.005 (n=70) |
| ml · B | -0.006 (n=138) | -0.002 (n=168) | -0.003 (n=164) | -0.000 (n=149) | -0.003 (n=25) | -0.001 (n=79) |
| total · T | +0.957 (n=93) | +0.305 (n=118) | +0.107 (n=122) | +0.025 (n=122) | -0.143 (n=21) | +0.222 (n=63) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 259 | -0.258 (-0.81) | – | – | – |
| spread · A · D | 288 | -0.157 (-0.57) | – | – | – |
| spread · B · E | 259 | -0.267 (-0.96) | – | – | – |
| spread · B · D | 288 | -0.195 (-0.73) | – | – | – |
| ml · A · E | 259 | – | 0.2246 | 0.2131 | +0.0115 (2.74) |
| ml · A · D | 288 | – | 0.2229 | 0.2128 | +0.0101 (2.25) |
| ml · B · E | 259 | – | 0.2241 | 0.2131 | +0.0110 (2.14) |
| ml · B · D | 288 | – | 0.2231 | 0.2128 | +0.0103 (2.14) |
| total · T · E | 259 | +0.127 (0.39) | – | – | – |
| total · T · D | 288 | -0.290 (-1.00) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._