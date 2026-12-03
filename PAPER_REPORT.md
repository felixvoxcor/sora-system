# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **252** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 30 · +2% | 70 · -2% | 111 · -7% | 166 · -17% | 192 · -13% | 31 · -8% |
| H6 | 36 · -11% | 75 · -11% | 133 · -4% | 194 · -8% | 215 · -7% | 37 · -2% |
| D | 44 · -5% | 82 · -7% | 131 · -3% | 183 · -4% | 222 · -3% | 30 · +2% |
| L | 48 · -21% | 86 · -9% | 123 · +1% | 179 · +2% | 211 · +0% | 38 · -29% |
| D+conf | 5 · +14%* | 12 · +12%* | 24 · +36%* | 37 · +30% | 49 · +14% | 12 · -4%* |
| D+fade | 26 · -12%* | 41 · -12% | 57 · -7% | 68 · -8% | 69 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -25% | 70 · -13% | 112 · -5% | 172 · -12% | 198 · -8% | 25 · -31%* |
| H6 | 53 · -0% | 87 · -4% | 133 · -9% | 195 · -9% | 225 · -9% | 27 · -36%* |
| D | 48 · +3% | 86 · -1% | 134 · -2% | 196 · -8% | 234 · -7% | 18 · -36%* |
| L | 43 · -7% | 79 · +1% | 125 · -9% | 171 · -4% | 210 · -8% | 39 · -27% |
| D+conf | 5 · -23%* | 13 · -12%* | 21 · -0%* | 38 · -4% | 49 · -2% | 2 · -100%* |
| D+fade | 22 · +3%* | 34 · +0% | 55 · -7% | 70 · -16% | 74 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -23% | 69 · -9% | 106 · -10% | 162 · -11% | 196 · -14% | 27 · -1%* |
| H6 | 48 · -25% | 88 · -11% | 126 · -12% | 198 · -4% | 222 · -3% | 30 · -1% |
| D | 48 · -25% | 90 · -15% | 130 · -9% | 188 · -3% | 222 · -2% | 30 · -31% |
| L | 58 · -27% | 89 · -16% | 126 · -7% | 182 · +1% | 214 · -2% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 26 · +31%* | 41 · +22% | 52 · +19% | 8 · -67%* |
| D+fade | 33 · -27% | 50 · -22% | 63 · -32% | 81 · -30% | 83 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -12% | 72 · -13% | 115 · -11% | 173 · -12% | 193 · -13% | 30 · -23% |
| H6 | 56 · -18% | 96 · -12% | 146 · -7% | 204 · -10% | 226 · -6% | 26 · -24%* |
| D | 50 · +3% | 85 · -5% | 140 · -1% | 205 · -5% | 223 · -5% | 29 · -19%* |
| L | 50 · +14% | 77 · -9% | 127 · -9% | 185 · -9% | 217 · -11% | 31 · +33% |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 16 · -6%* |
| D+fade | 34 · -27% | 48 · -17% | 69 · -15% | 86 · -16% | 88 · -18% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 62 · -14% | 84 · -9% | 126 · -5% | 174 · +1% | 49 · -34% |
| H6 | 21 · -28%* | 66 · -28% | 105 · -17% | 141 · -7% | 194 · -9% | 58 · -1% |
| D | 20 · -33%* | 70 · -18% | 110 · -10% | 152 · -12% | 199 · -6% | 53 · +8% |
| L | 20 · -42%* | 72 · -13% | 110 · -7% | 157 · -11% | 197 · -6% | 52 · -19% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 44 · +26% | 21 · +27%* |
| D+fade | 13 · -27%* | 38 · -29% | 56 · -15% | 69 · -22% | 76 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.216 (n=111) | +0.053 (n=133) | -0.008 (n=131) | -0.041 (n=123) | -0.042 (n=24) | -0.105 (n=57) |
| spread · B | +0.045 (n=112) | -0.015 (n=133) | -0.030 (n=134) | +0.032 (n=125) | -0.190 (n=21) | +0.036 (n=55) |
| ml · A | +0.000 (n=106) | -0.002 (n=126) | -0.001 (n=130) | +0.000 (n=126) | +0.003 (n=26) | -0.004 (n=63) |
| ml · B | -0.005 (n=115) | -0.002 (n=146) | -0.003 (n=140) | -0.001 (n=127) | -0.004 (n=20) | -0.001 (n=69) |
| total · T | +0.988 (n=84) | +0.381 (n=105) | +0.127 (n=110) | +0.009 (n=110) | -0.143 (n=21) | +0.250 (n=56) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 223 | -0.151 (-0.44) | – | – | – |
| spread · A · D | 252 | -0.031 (-0.11) | – | – | – |
| spread · B · E | 223 | -0.313 (-1.03) | – | – | – |
| spread · B · D | 252 | -0.197 (-0.68) | – | – | – |
| ml · A · E | 223 | – | 0.2213 | 0.2118 | +0.0095 (2.12) |
| ml · A · D | 252 | – | 0.2198 | 0.2118 | +0.0080 (1.66) |
| ml · B · E | 223 | – | 0.2202 | 0.2118 | +0.0083 (1.58) |
| ml · B · D | 252 | – | 0.2196 | 0.2118 | +0.0078 (1.60) |
| total · T · E | 223 | +0.215 (0.62) | – | – | – |
| total · T · D | 252 | -0.199 (-0.63) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._