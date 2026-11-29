# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **217** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 26 · +10%* | 60 · +2% | 94 · -6% | 144 · -19% | 165 · -14% | 28 · -5%* |
| H6 | 31 · -14% | 67 · -12% | 113 · -2% | 167 · -9% | 183 · -7% | 34 · -5% |
| D | 39 · -7% | 72 · -8% | 115 · -1% | 159 · -4% | 190 · -4% | 27 · -1%* |
| L | 41 · -16% | 76 · -10% | 108 · +1% | 154 · +4% | 179 · +0% | 35 · -28% |
| D+conf | 5 · +14%* | 11 · +4%* | 20 · +45%* | 28 · +31%* | 36 · +12% | 11 · -12%* |
| D+fade | 22 · -14%* | 35 · -13% | 49 · -3% | 59 · -7% | 60 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 63 · -9% | 97 · -6% | 149 · -10% | 170 · -6% | 23 · -25%* |
| H6 | 45 · +1% | 75 · -1% | 115 · -6% | 169 · -6% | 196 · -7% | 21 · -26%* |
| D | 44 · -0% | 75 · +2% | 118 · +2% | 170 · -3% | 201 · -4% | 16 · -28%* |
| L | 40 · -10% | 73 · -4% | 111 · -6% | 150 · +0% | 183 · -4% | 31 · -27% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 32 · +8% | 40 · +5% | 2 · -100%* |
| D+fade | 19 · +0%* | 29 · -2%* | 49 · -7% | 61 · -13% | 63 · -16% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 32 · -18% | 59 · -9% | 91 · -10% | 142 · -11% | 171 · -14% | 22 · +4%* |
| H6 | 41 · -32% | 78 · -10% | 108 · -11% | 170 · -7% | 190 · -7% | 27 · -1%* |
| D | 42 · -31% | 80 · -16% | 113 · -8% | 162 · -3% | 190 · -4% | 27 · -43%* |
| L | 51 · -30% | 80 · -15% | 111 · -4% | 157 · +3% | 183 · -3% | 30 · -12% |
| D+conf | 3 · +27%* | 15 · +36%* | 22 · +39%* | 34 · +23% | 42 · +23% | 7 · -62%* |
| D+fade | 29 · -30%* | 45 · -21% | 56 · -32% | 71 · -30% | 72 · -31% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 100 · -7% | 150 · -11% | 166 · -12% | 27 · -37%* |
| H6 | 48 · -25% | 84 · -10% | 127 · -6% | 176 · -13% | 196 · -8% | 21 · -39%* |
| D | 44 · -5% | 78 · -10% | 123 · -2% | 177 · -6% | 193 · -5% | 24 · -25%* |
| L | 47 · +7% | 72 · -12% | 114 · -12% | 160 · -9% | 188 · -12% | 25 · +39%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 30 · -8% | 33 · +3% | 12 · -21%* |
| D+fade | 31 · -42% | 44 · -25% | 61 · -20% | 76 · -22% | 77 · -23% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 57 · -13% | 77 · -11% | 109 · -11% | 150 · -5% | 43 · -38% |
| H6 | 17 · -33%* | 60 · -27% | 95 · -20% | 125 · -9% | 167 · -10% | 50 · -4% |
| D | 17 · -32%* | 62 · -17% | 96 · -10% | 134 · -13% | 170 · -7% | 47 · -3% |
| L | 18 · -36%* | 64 · -11% | 96 · -5% | 136 · -13% | 167 · -7% | 47 · -23% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 18 · +17%* |
| D+fade | 11 · -31%* | 34 · -38% | 48 · -24% | 60 · -30% | 65 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 124. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.191 (n=94) | -0.009 (n=113) | -0.009 (n=115) | -0.046 (n=108) | -0.150 (n=20) | -0.102 (n=49) |
| spread · B | +0.062 (n=97) | -0.070 (n=115) | +0.000 (n=118) | +0.036 (n=111) | -0.167 (n=18) | +0.041 (n=49) |
| ml · A | -0.000 (n=91) | -0.003 (n=108) | -0.002 (n=113) | +0.000 (n=111) | +0.001 (n=22) | -0.004 (n=56) |
| ml · B | -0.005 (n=100) | -0.003 (n=127) | -0.002 (n=123) | -0.001 (n=114) | -0.005 (n=18) | -0.002 (n=61) |
| total · T | +1.039 (n=77) | +0.389 (n=95) | +0.115 (n=96) | +0.010 (n=96) | -0.143 (n=21) | +0.167 (n=48) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 193 | -0.156 (-0.42) | – | – | – |
| spread · A · D | 217 | -0.092 (-0.29) | – | – | – |
| spread · B · E | 193 | -0.317 (-0.98) | – | – | – |
| spread · B · D | 217 | -0.201 (-0.64) | – | – | – |
| ml · A · E | 193 | – | 0.2161 | 0.2071 | +0.0090 (1.87) |
| ml · A · D | 217 | – | 0.2125 | 0.2040 | +0.0085 (1.69) |
| ml · B · E | 193 | – | 0.2141 | 0.2071 | +0.0070 (1.20) |
| ml · B · D | 217 | – | 0.2102 | 0.2040 | +0.0062 (1.19) |
| total · T · E | 193 | +0.195 (0.52) | – | – | – |
| total · T · D | 217 | -0.149 (-0.43) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._