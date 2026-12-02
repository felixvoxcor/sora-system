# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **239** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 29 · -2%* | 68 · -2% | 107 · -9% | 160 · -20% | 184 · -15% | 29 · -1%* |
| H6 | 34 · -16% | 72 · -16% | 127 · -4% | 187 · -8% | 204 · -7% | 35 · -2% |
| D | 42 · -9% | 79 · -11% | 127 · -4% | 177 · -5% | 211 · -4% | 28 · +2%* |
| L | 46 · -25% | 83 · -13% | 118 · -2% | 171 · +1% | 199 · -0% | 37 · -27% |
| D+conf | 5 · +14%* | 11 · +4%* | 23 · +34%* | 35 · +26% | 45 · +11% | 11 · -12%* |
| D+fade | 25 · -17%* | 40 · -15% | 55 · -7% | 66 · -8% | 67 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -22% | 67 · -12% | 107 · -5% | 165 · -13% | 189 · -9% | 24 · -28%* |
| H6 | 48 · -1% | 81 · -4% | 125 · -7% | 185 · -8% | 215 · -8% | 24 · -27%* |
| D | 45 · +2% | 82 · -0% | 128 · -0% | 186 · -6% | 222 · -6% | 17 · -32%* |
| L | 41 · -7% | 76 · -0% | 120 · -8% | 164 · -3% | 201 · -5% | 35 · -24% |
| D+conf | 5 · -23%* | 12 · -5%* | 20 · +5%* | 37 · -2% | 48 · -0% | 2 · -100%* |
| D+fade | 20 · +5%* | 32 · +1% | 53 · -7% | 66 · -14% | 69 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · -21% | 68 · -8% | 103 · -7% | 156 · -10% | 188 · -13% | 25 · +7%* |
| H6 | 45 · -26% | 85 · -11% | 119 · -10% | 189 · -4% | 211 · -4% | 28 · -5%* |
| D | 45 · -28% | 87 · -16% | 124 · -9% | 179 · -4% | 211 · -5% | 28 · -45%* |
| L | 56 · -30% | 86 · -17% | 120 · -7% | 172 · +2% | 202 · -3% | 33 · -17% |
| D+conf | 3 · +27%* | 16 · +28%* | 25 · +36%* | 40 · +25% | 50 · +24% | 8 · -67%* |
| D+fade | 32 · -25% | 49 · -20% | 61 · -32% | 79 · -30% | 81 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 42 · -11% | 69 · -19% | 110 · -12% | 165 · -15% | 183 · -15% | 30 · -23% |
| H6 | 50 · -28% | 89 · -15% | 138 · -8% | 195 · -12% | 215 · -7% | 24 · -31%* |
| D | 46 · -10% | 81 · -13% | 134 · -4% | 195 · -8% | 212 · -8% | 27 · -13%* |
| L | 48 · +4% | 73 · -13% | 122 · -13% | 178 · -12% | 208 · -14% | 27 · +43%* |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 15 · -0%* |
| D+fade | 32 · -44% | 46 · -28% | 67 · -22% | 83 · -24% | 84 · -25% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 60 · -14% | 81 · -10% | 120 · -6% | 167 · -1% | 46 · -33% |
| H6 | 21 · -28%* | 66 · -28% | 103 · -19% | 136 · -8% | 185 · -10% | 54 · -4% |
| D | 20 · -33%* | 68 · -18% | 105 · -11% | 147 · -13% | 189 · -7% | 50 · +3% |
| L | 20 · -42%* | 70 · -13% | 106 · -7% | 151 · -13% | 186 · -8% | 50 · -24% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 42 · +23% | 20 · +24%* |
| D+fade | 13 · -27%* | 37 · -33% | 54 · -19% | 67 · -26% | 72 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.215 (n=107) | +0.047 (n=127) | +0.008 (n=127) | -0.042 (n=118) | -0.043 (n=23) | -0.073 (n=55) |
| spread · B | +0.056 (n=107) | -0.040 (n=125) | -0.031 (n=128) | +0.033 (n=120) | -0.200 (n=20) | +0.038 (n=53) |
| ml · A | +0.000 (n=103) | -0.003 (n=119) | -0.001 (n=124) | +0.000 (n=120) | +0.003 (n=25) | -0.004 (n=61) |
| ml · B | -0.005 (n=110) | -0.003 (n=138) | -0.003 (n=134) | -0.001 (n=122) | -0.004 (n=20) | -0.001 (n=67) |
| total · T | +1.012 (n=81) | +0.388 (n=103) | +0.133 (n=105) | +0.009 (n=106) | -0.143 (n=21) | +0.241 (n=54) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 213 | -0.219 (-0.63) | – | – | – |
| spread · A · D | 239 | -0.211 (-0.71) | – | – | – |
| spread · B · E | 213 | -0.374 (-1.19) | – | – | – |
| spread · B · D | 239 | -0.279 (-0.93) | – | – | – |
| ml · A · E | 213 | – | 0.2179 | 0.2089 | +0.0090 (1.94) |
| ml · A · D | 239 | – | 0.2160 | 0.2066 | +0.0093 (1.94) |
| ml · B · E | 213 | – | 0.2175 | 0.2089 | +0.0086 (1.59) |
| ml · B · D | 239 | – | 0.2153 | 0.2066 | +0.0086 (1.74) |
| total · T · E | 213 | +0.229 (0.65) | – | – | – |
| total · T · D | 239 | -0.208 (-0.65) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._