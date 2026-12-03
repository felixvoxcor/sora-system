# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **253** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 30 · +2% | 70 · -2% | 111 · -7% | 166 · -17% | 193 · -13% | 31 · -8% |
| H6 | 36 · -11% | 75 · -11% | 133 · -4% | 195 · -7% | 216 · -6% | 37 · -2% |
| D | 44 · -5% | 82 · -7% | 131 · -3% | 184 · -4% | 223 · -2% | 30 · +2% |
| L | 48 · -21% | 86 · -9% | 123 · +1% | 180 · +3% | 212 · +1% | 38 · -29% |
| D+conf | 5 · +14%* | 12 · +12%* | 24 · +36%* | 37 · +30% | 49 · +14% | 12 · -4%* |
| D+fade | 26 · -12%* | 41 · -12% | 57 · -7% | 69 · -6% | 70 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -25% | 70 · -13% | 113 · -4% | 173 · -12% | 199 · -8% | 25 · -31%* |
| H6 | 53 · -0% | 87 · -4% | 134 · -8% | 196 · -9% | 226 · -8% | 27 · -36%* |
| D | 48 · +3% | 86 · -1% | 134 · -2% | 197 · -7% | 235 · -7% | 18 · -36%* |
| L | 43 · -7% | 79 · +1% | 125 · -9% | 171 · -4% | 211 · -7% | 39 · -27% |
| D+conf | 5 · -23%* | 13 · -12%* | 21 · -0%* | 38 · -4% | 49 · -2% | 2 · -100%* |
| D+fade | 22 · +3%* | 34 · +0% | 55 · -7% | 71 · -15% | 75 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -23% | 69 · -9% | 106 · -10% | 163 · -11% | 197 · -14% | 27 · -1%* |
| H6 | 48 · -25% | 88 · -11% | 126 · -12% | 198 · -4% | 222 · -3% | 31 · -0% |
| D | 48 · -25% | 90 · -15% | 130 · -9% | 189 · -3% | 223 · -2% | 30 · -31% |
| L | 58 · -27% | 89 · -16% | 126 · -7% | 183 · +1% | 215 · -2% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 26 · +31%* | 41 · +22% | 52 · +19% | 8 · -67%* |
| D+fade | 33 · -27% | 50 · -22% | 63 · -32% | 82 · -29% | 84 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -12% | 72 · -13% | 116 · -10% | 174 · -12% | 194 · -13% | 30 · -23% |
| H6 | 56 · -18% | 96 · -12% | 146 · -7% | 205 · -10% | 227 · -6% | 26 · -24%* |
| D | 50 · +3% | 85 · -5% | 141 · -1% | 206 · -5% | 224 · -5% | 29 · -19%* |
| L | 50 · +14% | 77 · -9% | 127 · -9% | 185 · -9% | 218 · -11% | 31 · +33% |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 16 · -6%* |
| D+fade | 34 · -27% | 48 · -17% | 70 · -14% | 87 · -15% | 89 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 62 · -14% | 84 · -9% | 127 · -4% | 175 · +1% | 49 · -34% |
| H6 | 21 · -28%* | 66 · -28% | 105 · -17% | 141 · -7% | 194 · -9% | 59 · +0% |
| D | 20 · -33%* | 70 · -18% | 110 · -10% | 152 · -12% | 199 · -6% | 54 · +9% |
| L | 20 · -42%* | 72 · -13% | 110 · -7% | 157 · -11% | 197 · -6% | 53 · -17% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 44 · +26% | 22 · +30%* |
| D+fade | 13 · -27%* | 38 · -29% | 56 · -15% | 69 · -22% | 76 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.216 (n=111) | +0.053 (n=133) | -0.008 (n=131) | -0.041 (n=123) | -0.042 (n=24) | -0.105 (n=57) |
| spread · B | +0.027 (n=113) | -0.022 (n=134) | -0.030 (n=134) | +0.032 (n=125) | -0.190 (n=21) | +0.036 (n=55) |
| ml · A | +0.000 (n=106) | -0.002 (n=126) | -0.001 (n=130) | +0.000 (n=126) | +0.003 (n=26) | -0.004 (n=63) |
| ml · B | -0.005 (n=116) | -0.002 (n=146) | -0.003 (n=141) | -0.001 (n=127) | -0.004 (n=20) | -0.001 (n=70) |
| total · T | +0.988 (n=84) | +0.381 (n=105) | +0.127 (n=110) | +0.009 (n=110) | -0.143 (n=21) | +0.250 (n=56) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 224 | -0.151 (-0.44) | – | – | – |
| spread · A · D | 253 | -0.031 (-0.11) | – | – | – |
| spread · B · E | 224 | -0.309 (-1.02) | – | – | – |
| spread · B · D | 253 | -0.195 (-0.67) | – | – | – |
| ml · A · E | 224 | – | 0.2205 | 0.2111 | +0.0094 (2.11) |
| ml · A · D | 253 | – | 0.2191 | 0.2112 | +0.0079 (1.65) |
| ml · B · E | 224 | – | 0.2194 | 0.2111 | +0.0082 (1.56) |
| ml · B · D | 253 | – | 0.2189 | 0.2112 | +0.0077 (1.58) |
| total · T · E | 224 | +0.221 (0.64) | – | – | – |
| total · T · D | 253 | -0.198 (-0.63) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._