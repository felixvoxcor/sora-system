# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **230** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 65 · -0% | 103 · -7% | 153 · -19% | 176 · -13% | 29 · -1%* |
| H6 | 33 · -19% | 70 · -16% | 122 · -5% | 180 · -9% | 196 · -8% | 34 · -5% |
| D | 41 · -12% | 75 · -11% | 121 · -2% | 171 · -4% | 203 · -3% | 27 · -1%* |
| L | 44 · -22% | 79 · -13% | 113 · -1% | 164 · +3% | 191 · +1% | 36 · -30% |
| D+conf | 5 · +14%* | 11 · +4%* | 22 · +40%* | 34 · +30% | 42 · +15% | 11 · -12%* |
| D+fade | 24 · -21%* | 38 · -20% | 52 · -9% | 63 · -10% | 64 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 64 · -7% | 102 · -3% | 159 · -11% | 182 · -7% | 23 · -25%* |
| H6 | 46 · -1% | 77 · -4% | 120 · -8% | 177 · -8% | 206 · -8% | 24 · -27%* |
| D | 44 · -0% | 79 · +1% | 123 · +1% | 179 · -5% | 214 · -6% | 16 · -28%* |
| L | 40 · -10% | 75 · -1% | 117 · -8% | 159 · -2% | 193 · -5% | 34 · -22% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 34 · +7% | 44 · +4% | 2 · -100%* |
| D+fade | 19 · +0%* | 31 · -2% | 52 · -9% | 65 · -16% | 68 · -19% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -18% | 65 · -9% | 99 · -7% | 151 · -9% | 181 · -11% | 24 · +4%* |
| H6 | 44 · -33% | 82 · -12% | 115 · -10% | 181 · -6% | 203 · -6% | 27 · -1%* |
| D | 44 · -35% | 84 · -18% | 119 · -8% | 173 · -2% | 203 · -3% | 27 · -43%* |
| L | 54 · -34% | 83 · -18% | 115 · -6% | 166 · +3% | 194 · -2% | 32 · -14% |
| D+conf | 3 · +27%* | 15 · +36%* | 24 · +42%* | 39 · +28% | 48 · +29% | 7 · -62%* |
| D+fade | 31 · -34% | 48 · -26% | 59 · -36% | 76 · -32% | 77 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 105 · -8% | 160 · -12% | 177 · -13% | 28 · -30%* |
| H6 | 48 · -25% | 86 · -12% | 132 · -10% | 186 · -14% | 206 · -9% | 24 · -31%* |
| D | 44 · -5% | 79 · -11% | 128 · -6% | 188 · -9% | 204 · -8% | 26 · -16%* |
| L | 47 · +7% | 72 · -12% | 119 · -14% | 171 · -11% | 200 · -13% | 26 · +33%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 33 · -6% | 36 · +5% | 14 · -4%* |
| D+fade | 31 · -42% | 45 · -27% | 65 · -25% | 81 · -27% | 82 · -28% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 59 · -16% | 80 · -12% | 117 · -9% | 160 · -3% | 45 · -36% |
| H6 | 19 · -30%* | 63 · -28% | 100 · -18% | 132 · -8% | 177 · -11% | 53 · -3% |
| D | 18 · -36%* | 65 · -18% | 102 · -10% | 143 · -13% | 181 · -8% | 49 · +1% |
| L | 19 · -39%* | 67 · -12% | 102 · -7% | 146 · -14% | 178 · -9% | 49 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 19 · +20%* |
| D+fade | 12 · -37%* | 36 · -36% | 53 · -21% | 66 · -28% | 71 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.214 (n=103) | +0.049 (n=122) | +0.017 (n=121) | -0.044 (n=113) | -0.045 (n=22) | -0.115 (n=52) |
| spread · B | +0.059 (n=102) | -0.092 (n=120) | -0.016 (n=123) | +0.034 (n=117) | -0.167 (n=18) | +0.038 (n=52) |
| ml · A | +0.000 (n=99) | -0.002 (n=115) | -0.001 (n=119) | +0.000 (n=115) | +0.003 (n=24) | -0.004 (n=59) |
| ml · B | -0.005 (n=105) | -0.004 (n=132) | -0.003 (n=128) | -0.001 (n=119) | -0.005 (n=18) | -0.001 (n=65) |
| total · T | +0.988 (n=80) | +0.390 (n=100) | +0.127 (n=102) | +0.010 (n=102) | -0.143 (n=21) | +0.170 (n=53) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 205 | -0.188 (-0.53) | – | – | – |
| spread · A · D | 230 | -0.188 (-0.62) | – | – | – |
| spread · B · E | 205 | -0.320 (-1.00) | – | – | – |
| spread · B · D | 230 | -0.252 (-0.82) | – | – | – |
| ml · A · E | 205 | – | 0.2169 | 0.2086 | +0.0084 (1.78) |
| ml · A · D | 230 | – | 0.2131 | 0.2044 | +0.0087 (1.77) |
| ml · B · E | 205 | – | 0.2154 | 0.2086 | +0.0069 (1.24) |
| ml · B · D | 230 | – | 0.2120 | 0.2044 | +0.0076 (1.51) |
| total · T · E | 205 | +0.149 (0.41) | – | – | – |
| total · T · D | 230 | -0.187 (-0.57) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._