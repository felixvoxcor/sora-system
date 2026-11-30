# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **226** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 64 · -2% | 100 · -8% | 150 · -20% | 173 · -14% | 29 · -1%* |
| H6 | 33 · -19% | 70 · -16% | 119 · -6% | 176 · -10% | 192 · -9% | 34 · -5% |
| D | 41 · -12% | 75 · -11% | 120 · -3% | 167 · -5% | 199 · -4% | 27 · -1%* |
| L | 44 · -22% | 79 · -13% | 113 · -1% | 161 · +3% | 187 · -0% | 36 · -30% |
| D+conf | 5 · +14%* | 11 · +4%* | 22 · +40%* | 31 · +30% | 39 · +14% | 11 · -12%* |
| D+fade | 24 · -21%* | 38 · -20% | 52 · -9% | 63 · -10% | 64 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 64 · -7% | 100 · -5% | 157 · -12% | 179 · -7% | 23 · -25%* |
| H6 | 45 · +1% | 76 · -3% | 118 · -8% | 173 · -9% | 202 · -8% | 24 · -27%* |
| D | 44 · -0% | 77 · +1% | 121 · +1% | 176 · -6% | 210 · -6% | 16 · -28%* |
| L | 40 · -10% | 74 · -2% | 116 · -8% | 157 · -3% | 190 · -7% | 33 · -20% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 33 · +5% | 43 · +2% | 2 · -100%* |
| D+fade | 19 · +0%* | 30 · -5% | 51 · -11% | 64 · -17% | 66 · -20% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -18% | 64 · -10% | 97 · -8% | 148 · -10% | 178 · -12% | 24 · +4%* |
| H6 | 43 · -35% | 81 · -13% | 112 · -13% | 177 · -7% | 199 · -8% | 27 · -1%* |
| D | 44 · -35% | 83 · -19% | 118 · -9% | 169 · -4% | 199 · -5% | 27 · -43%* |
| L | 54 · -34% | 83 · -18% | 115 · -6% | 164 · +2% | 190 · -3% | 32 · -14% |
| D+conf | 3 · +27%* | 15 · +36%* | 24 · +42%* | 36 · +26% | 45 · +28% | 7 · -62%* |
| D+fade | 31 · -34% | 48 · -26% | 59 · -36% | 76 · -32% | 77 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 102 · -7% | 157 · -11% | 174 · -13% | 28 · -30%* |
| H6 | 48 · -25% | 85 · -11% | 129 · -8% | 182 · -13% | 202 · -8% | 24 · -31%* |
| D | 44 · -5% | 79 · -11% | 126 · -4% | 184 · -8% | 200 · -7% | 26 · -16%* |
| L | 47 · +7% | 72 · -12% | 118 · -13% | 167 · -11% | 196 · -13% | 26 · +33%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 32 · -8% | 35 · +3% | 14 · -4%* |
| D+fade | 31 · -42% | 45 · -27% | 64 · -24% | 79 · -25% | 80 · -26% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 59 · -16% | 80 · -12% | 115 · -9% | 158 · -3% | 44 · -39% |
| H6 | 19 · -30%* | 63 · -28% | 99 · -19% | 130 · -8% | 174 · -10% | 52 · -4% |
| D | 18 · -36%* | 65 · -18% | 100 · -10% | 140 · -13% | 178 · -8% | 48 · -1% |
| L | 19 · -39%* | 67 · -12% | 99 · -6% | 142 · -13% | 174 · -8% | 49 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 19 · +20%* |
| D+fade | 12 · -37%* | 36 · -36% | 51 · -21% | 64 · -28% | 69 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.180 (n=100) | +0.017 (n=119) | +0.000 (n=120) | -0.044 (n=113) | -0.045 (n=22) | -0.115 (n=52) |
| spread · B | +0.060 (n=100) | -0.068 (n=118) | +0.000 (n=121) | +0.034 (n=116) | -0.167 (n=18) | +0.039 (n=51) |
| ml · A | +0.000 (n=97) | -0.003 (n=112) | -0.001 (n=118) | +0.000 (n=115) | +0.003 (n=24) | -0.004 (n=59) |
| ml · B | -0.005 (n=102) | -0.003 (n=129) | -0.002 (n=126) | -0.001 (n=118) | -0.005 (n=18) | -0.001 (n=64) |
| total · T | +0.988 (n=80) | +0.394 (n=99) | +0.130 (n=100) | +0.000 (n=99) | -0.143 (n=21) | +0.176 (n=51) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 202 | -0.231 (-0.64) | – | – | – |
| spread · A · D | 226 | -0.211 (-0.69) | – | – | – |
| spread · B · E | 202 | -0.330 (-1.02) | – | – | – |
| spread · B · D | 226 | -0.239 (-0.77) | – | – | – |
| ml · A · E | 202 | – | 0.2186 | 0.2095 | +0.0092 (1.93) |
| ml · A · D | 226 | – | 0.2149 | 0.2053 | +0.0096 (1.93) |
| ml · B · E | 202 | – | 0.2162 | 0.2095 | +0.0067 (1.21) |
| ml · B · D | 226 | – | 0.2125 | 0.2053 | +0.0071 (1.40) |
| total · T · E | 202 | +0.148 (0.41) | – | – | – |
| total · T · D | 226 | -0.186 (-0.55) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._