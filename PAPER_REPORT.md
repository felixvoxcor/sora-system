# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **228** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 65 · -0% | 102 · -8% | 152 · -20% | 175 · -14% | 29 · -1%* |
| H6 | 33 · -19% | 70 · -16% | 121 · -6% | 178 · -10% | 194 · -9% | 34 · -5% |
| D | 41 · -12% | 75 · -11% | 120 · -3% | 169 · -5% | 201 · -4% | 27 · -1%* |
| L | 44 · -22% | 79 · -13% | 113 · -1% | 163 · +3% | 189 · -0% | 36 · -30% |
| D+conf | 5 · +14%* | 11 · +4%* | 22 · +40%* | 33 · +28% | 41 · +13% | 11 · -12%* |
| D+fade | 24 · -21%* | 38 · -20% | 52 · -9% | 63 · -10% | 64 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 64 · -7% | 101 · -4% | 158 · -12% | 181 · -7% | 23 · -25%* |
| H6 | 45 · +1% | 76 · -3% | 119 · -7% | 175 · -8% | 204 · -8% | 24 · -27%* |
| D | 44 · -0% | 78 · +2% | 122 · +2% | 177 · -5% | 212 · -6% | 16 · -28%* |
| L | 40 · -10% | 75 · -1% | 117 · -8% | 158 · -3% | 191 · -6% | 34 · -22% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 33 · +5% | 43 · +2% | 2 · -100%* |
| D+fade | 19 · +0%* | 31 · -2% | 52 · -9% | 65 · -16% | 68 · -19% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -18% | 64 · -10% | 98 · -8% | 150 · -10% | 180 · -12% | 24 · +4%* |
| H6 | 43 · -35% | 81 · -13% | 113 · -12% | 179 · -7% | 201 · -7% | 27 · -1%* |
| D | 44 · -35% | 83 · -19% | 118 · -9% | 171 · -3% | 201 · -4% | 27 · -43%* |
| L | 54 · -34% | 83 · -18% | 115 · -6% | 165 · +3% | 192 · -2% | 32 · -14% |
| D+conf | 3 · +27%* | 15 · +36%* | 24 · +42%* | 38 · +27% | 47 · +29% | 7 · -62%* |
| D+fade | 31 · -34% | 48 · -26% | 59 · -36% | 76 · -32% | 77 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 104 · -9% | 159 · -12% | 176 · -14% | 28 · -30%* |
| H6 | 48 · -25% | 85 · -11% | 131 · -9% | 184 · -14% | 204 · -9% | 24 · -31%* |
| D | 44 · -5% | 79 · -11% | 127 · -5% | 186 · -9% | 202 · -8% | 26 · -16%* |
| L | 47 · +7% | 72 · -12% | 119 · -14% | 169 · -12% | 198 · -14% | 26 · +33%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 32 · -8% | 35 · +3% | 14 · -4%* |
| D+fade | 31 · -42% | 45 · -27% | 65 · -25% | 81 · -27% | 82 · -28% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 59 · -16% | 80 · -12% | 116 · -10% | 159 · -4% | 45 · -36% |
| H6 | 19 · -30%* | 63 · -28% | 99 · -19% | 131 · -8% | 175 · -11% | 53 · -3% |
| D | 18 · -36%* | 65 · -18% | 101 · -11% | 141 · -13% | 179 · -8% | 49 · +1% |
| L | 19 · -39%* | 67 · -12% | 100 · -7% | 144 · -14% | 176 · -9% | 49 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 19 · +20%* |
| D+fade | 12 · -37%* | 36 · -36% | 52 · -23% | 65 · -30% | 70 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.206 (n=102) | +0.033 (n=121) | +0.000 (n=120) | -0.044 (n=113) | -0.045 (n=22) | -0.115 (n=52) |
| spread · B | +0.050 (n=101) | -0.076 (n=119) | +0.000 (n=122) | +0.034 (n=117) | -0.167 (n=18) | +0.038 (n=52) |
| ml · A | +0.000 (n=98) | -0.003 (n=113) | -0.001 (n=118) | +0.000 (n=115) | +0.003 (n=24) | -0.004 (n=59) |
| ml · B | -0.006 (n=104) | -0.003 (n=131) | -0.002 (n=127) | -0.001 (n=119) | -0.005 (n=18) | -0.001 (n=65) |
| total · T | +0.988 (n=80) | +0.394 (n=99) | +0.129 (n=101) | +0.000 (n=100) | -0.143 (n=21) | +0.173 (n=52) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 204 | -0.200 (-0.56) | – | – | – |
| spread · A · D | 228 | -0.198 (-0.65) | – | – | – |
| spread · B · E | 204 | -0.328 (-1.02) | – | – | – |
| spread · B · D | 228 | -0.233 (-0.75) | – | – | – |
| ml · A · E | 204 | – | 0.2174 | 0.2086 | +0.0088 (1.85) |
| ml · A · D | 228 | – | 0.2138 | 0.2045 | +0.0093 (1.89) |
| ml · B · E | 204 | – | 0.2158 | 0.2086 | +0.0072 (1.29) |
| ml · B · D | 228 | – | 0.2120 | 0.2045 | +0.0075 (1.48) |
| total · T · E | 204 | +0.143 (0.40) | – | – | – |
| total · T · D | 228 | -0.190 (-0.57) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._