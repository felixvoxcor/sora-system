# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **235** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 65 · -0% | 104 · -8% | 156 · -19% | 180 · -14% | 29 · -1%* |
| H6 | 33 · -19% | 70 · -16% | 124 · -3% | 184 · -8% | 201 · -7% | 34 · -5% |
| D | 41 · -12% | 77 · -11% | 123 · -2% | 173 · -4% | 207 · -3% | 28 · +2%* |
| L | 45 · -24% | 81 · -13% | 115 · -1% | 167 · +3% | 195 · +1% | 37 · -27% |
| D+conf | 5 · +14%* | 11 · +4%* | 22 · +40%* | 34 · +30% | 44 · +14% | 11 · -12%* |
| D+fade | 24 · -21%* | 39 · -18% | 53 · -7% | 64 · -8% | 65 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -20% | 65 · -9% | 105 · -4% | 163 · -12% | 186 · -8% | 23 · -25%* |
| H6 | 47 · +1% | 80 · -3% | 124 · -6% | 182 · -8% | 211 · -8% | 24 · -27%* |
| D | 45 · +2% | 81 · +1% | 126 · -0% | 183 · -5% | 219 · -5% | 16 · -28%* |
| L | 41 · -7% | 76 · -0% | 120 · -8% | 163 · -3% | 198 · -6% | 34 · -22% |
| D+conf | 5 · -23%* | 12 · -5%* | 20 · +5%* | 36 · +1% | 47 · +2% | 2 · -100%* |
| D+fade | 20 · +5%* | 32 · +1% | 53 · -7% | 66 · -14% | 69 · -18% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -18% | 65 · -9% | 100 · -8% | 153 · -10% | 184 · -13% | 25 · +7%* |
| H6 | 44 · -33% | 82 · -12% | 116 · -11% | 185 · -5% | 207 · -5% | 28 · -5%* |
| D | 44 · -35% | 84 · -18% | 121 · -10% | 175 · -4% | 207 · -4% | 28 · -45%* |
| L | 54 · -34% | 84 · -19% | 117 · -7% | 169 · +1% | 198 · -3% | 33 · -17% |
| D+conf | 3 · +27%* | 15 · +36%* | 24 · +42%* | 39 · +28% | 49 · +27% | 8 · -67%* |
| D+fade | 31 · -34% | 48 · -26% | 60 · -37% | 77 · -33% | 79 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -9% | 68 · -17% | 108 · -11% | 163 · -13% | 180 · -15% | 29 · -32%* |
| H6 | 49 · -27% | 88 · -14% | 136 · -8% | 191 · -13% | 211 · -8% | 24 · -31%* |
| D | 45 · -8% | 80 · -12% | 132 · -5% | 192 · -9% | 209 · -8% | 26 · -16%* |
| L | 48 · +4% | 73 · -13% | 121 · -16% | 174 · -13% | 204 · -15% | 27 · +43%* |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 35 · -11% | 39 · -3% | 14 · -4%* |
| D+fade | 32 · -44% | 46 · -28% | 66 · -26% | 82 · -28% | 83 · -28% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 59 · -16% | 80 · -12% | 119 · -7% | 163 · -3% | 46 · -33% |
| H6 | 20 · -33%* | 65 · -30% | 102 · -20% | 135 · -8% | 181 · -11% | 54 · -4% |
| D | 19 · -40%* | 67 · -20% | 104 · -12% | 146 · -14% | 186 · -8% | 49 · +1% |
| L | 20 · -42%* | 69 · -14% | 105 · -8% | 150 · -14% | 183 · -8% | 49 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 42 · +23% | 19 · +20%* |
| D+fade | 12 · -37%* | 36 · -36% | 53 · -21% | 66 · -28% | 71 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.221 (n=104) | +0.056 (n=124) | +0.008 (n=123) | -0.043 (n=115) | -0.045 (n=22) | -0.113 (n=53) |
| spread · B | +0.057 (n=105) | -0.024 (n=124) | -0.024 (n=126) | +0.033 (n=120) | -0.200 (n=20) | +0.038 (n=53) |
| ml · A | +0.001 (n=100) | -0.002 (n=116) | -0.001 (n=121) | +0.000 (n=117) | +0.003 (n=24) | -0.004 (n=60) |
| ml · B | -0.005 (n=108) | -0.003 (n=136) | -0.003 (n=132) | -0.001 (n=121) | -0.004 (n=20) | -0.001 (n=66) |
| total · T | +0.988 (n=80) | +0.353 (n=102) | +0.096 (n=104) | +0.000 (n=105) | -0.143 (n=21) | +0.170 (n=53) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 209 | -0.211 (-0.60) | – | – | – |
| spread · A · D | 235 | -0.211 (-0.70) | – | – | – |
| spread · B · E | 209 | -0.333 (-1.05) | – | – | – |
| spread · B · D | 235 | -0.263 (-0.87) | – | – | – |
| ml · A · E | 209 | – | 0.2160 | 0.2073 | +0.0087 (1.88) |
| ml · A · D | 235 | – | 0.2142 | 0.2051 | +0.0091 (1.89) |
| ml · B · E | 209 | – | 0.2151 | 0.2073 | +0.0079 (1.44) |
| ml · B · D | 235 | – | 0.2135 | 0.2051 | +0.0084 (1.70) |
| total · T · E | 209 | +0.169 (0.47) | – | – | – |
| total · T · D | 235 | -0.250 (-0.77) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._