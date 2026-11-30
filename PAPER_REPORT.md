# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **227** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 64 · -2% | 101 · -9% | 151 · -20% | 174 · -14% | 29 · -1%* |
| H6 | 33 · -19% | 70 · -16% | 120 · -6% | 177 · -11% | 193 · -9% | 34 · -5% |
| D | 41 · -12% | 75 · -11% | 120 · -3% | 168 · -6% | 200 · -5% | 27 · -1%* |
| L | 44 · -22% | 79 · -13% | 113 · -1% | 162 · +2% | 188 · -1% | 36 · -30% |
| D+conf | 5 · +14%* | 11 · +4%* | 22 · +40%* | 32 · +26% | 40 · +11% | 11 · -12%* |
| D+fade | 24 · -21%* | 38 · -20% | 52 · -9% | 63 · -10% | 64 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 64 · -7% | 101 · -4% | 158 · -12% | 180 · -7% | 23 · -25%* |
| H6 | 45 · +1% | 76 · -3% | 119 · -7% | 174 · -8% | 203 · -8% | 24 · -27%* |
| D | 44 · -0% | 78 · +2% | 122 · +2% | 177 · -5% | 211 · -5% | 16 · -28%* |
| L | 40 · -10% | 75 · -1% | 117 · -8% | 158 · -3% | 191 · -6% | 33 · -20% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 33 · +5% | 43 · +2% | 2 · -100%* |
| D+fade | 19 · +0%* | 31 · -2% | 52 · -9% | 65 · -16% | 67 · -18% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -18% | 64 · -10% | 98 · -8% | 149 · -10% | 179 · -12% | 24 · +4%* |
| H6 | 43 · -35% | 81 · -13% | 113 · -12% | 178 · -7% | 200 · -7% | 27 · -1%* |
| D | 44 · -35% | 83 · -19% | 118 · -9% | 170 · -4% | 200 · -4% | 27 · -43%* |
| L | 54 · -34% | 83 · -18% | 115 · -6% | 165 · +3% | 191 · -2% | 32 · -14% |
| D+conf | 3 · +27%* | 15 · +36%* | 24 · +42%* | 37 · +27% | 46 · +29% | 7 · -62%* |
| D+fade | 31 · -34% | 48 · -26% | 59 · -36% | 76 · -32% | 77 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 103 · -8% | 158 · -12% | 175 · -13% | 28 · -30%* |
| H6 | 48 · -25% | 85 · -11% | 130 · -9% | 183 · -13% | 203 · -8% | 24 · -31%* |
| D | 44 · -5% | 79 · -11% | 127 · -5% | 185 · -8% | 201 · -7% | 26 · -16%* |
| L | 47 · +7% | 72 · -12% | 119 · -14% | 168 · -12% | 197 · -13% | 26 · +33%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 32 · -8% | 35 · +3% | 14 · -4%* |
| D+fade | 31 · -42% | 45 · -27% | 65 · -25% | 80 · -26% | 81 · -27% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 59 · -16% | 80 · -12% | 116 · -10% | 159 · -4% | 44 · -39% |
| H6 | 19 · -30%* | 63 · -28% | 99 · -19% | 131 · -8% | 175 · -11% | 52 · -4% |
| D | 18 · -36%* | 65 · -18% | 101 · -11% | 141 · -13% | 179 · -8% | 48 · -1% |
| L | 19 · -39%* | 67 · -12% | 100 · -7% | 143 · -13% | 175 · -8% | 49 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 19 · +20%* |
| D+fade | 12 · -37%* | 36 · -36% | 52 · -23% | 65 · -30% | 70 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.188 (n=101) | +0.025 (n=120) | +0.000 (n=120) | -0.044 (n=113) | -0.045 (n=22) | -0.115 (n=52) |
| spread · B | +0.050 (n=101) | -0.076 (n=119) | +0.000 (n=122) | +0.034 (n=117) | -0.167 (n=18) | +0.038 (n=52) |
| ml · A | +0.000 (n=98) | -0.003 (n=113) | -0.001 (n=118) | +0.000 (n=115) | +0.003 (n=24) | -0.004 (n=59) |
| ml · B | -0.005 (n=103) | -0.003 (n=130) | -0.002 (n=127) | -0.001 (n=119) | -0.005 (n=18) | -0.001 (n=65) |
| total · T | +0.988 (n=80) | +0.394 (n=99) | +0.129 (n=101) | +0.000 (n=100) | -0.143 (n=21) | +0.173 (n=52) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 203 | -0.232 (-0.64) | – | – | – |
| spread · A · D | 227 | -0.210 (-0.69) | – | – | – |
| spread · B · E | 203 | -0.327 (-1.02) | – | – | – |
| spread · B · D | 227 | -0.233 (-0.75) | – | – | – |
| ml · A · E | 203 | – | 0.2182 | 0.2094 | +0.0089 (1.87) |
| ml · A · D | 227 | – | 0.2146 | 0.2052 | +0.0094 (1.90) |
| ml · B · E | 203 | – | 0.2164 | 0.2094 | +0.0070 (1.26) |
| ml · B · D | 227 | – | 0.2126 | 0.2052 | +0.0074 (1.47) |
| total · T · E | 203 | +0.143 (0.39) | – | – | – |
| total · T · D | 227 | -0.191 (-0.57) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._