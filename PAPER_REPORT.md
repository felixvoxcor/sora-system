# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **276** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · +0% | 78 · -5% | 125 · -8% | 182 · -18% | 214 · -13% | 33 · -8% |
| H6 | 42 · -14% | 83 · -13% | 146 · -5% | 212 · -8% | 236 · -8% | 40 · -5% |
| D | 50 · -13% | 93 · -10% | 145 · -4% | 201 · -5% | 244 · -5% | 32 · +1% |
| L | 56 · -29% | 98 · -13% | 137 · -1% | 198 · +0% | 232 · -2% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 27 · +42%* | 40 · +34% | 53 · +16% | 12 · -4%* |
| D+fade | 30 · -24% | 47 · -19% | 63 · -13% | 76 · -13% | 77 · -14% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -21% | 81 · -10% | 125 · -4% | 189 · -10% | 218 · -6% | 29 · -28%* |
| H6 | 61 · -1% | 100 · -5% | 149 · -7% | 214 · -8% | 246 · -8% | 30 · -36% |
| D | 56 · +2% | 98 · -3% | 147 · -3% | 216 · -7% | 256 · -7% | 20 · -33%* |
| L | 51 · -11% | 90 · -3% | 139 · -10% | 189 · -5% | 231 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 16 · -5%* | 24 · +3%* | 41 · -2% | 52 · -1% | 3 · -36%* |
| D+fade | 25 · -1%* | 39 · -8% | 61 · -10% | 80 · -17% | 85 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -29% | 79 · -13% | 119 · -12% | 179 · -13% | 214 · -16% | 33 · +15% |
| H6 | 54 · -28% | 96 · -13% | 139 · -14% | 216 · -6% | 240 · -5% | 36 · -6% |
| D | 53 · -28% | 100 · -20% | 144 · -11% | 208 · -5% | 244 · -5% | 32 · -30% |
| L | 66 · -30% | 100 · -19% | 140 · -9% | 203 · -2% | 236 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 69 · -34% | 91 · -32% | 93 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · -13% | 82 · -16% | 130 · -14% | 191 · -15% | 215 · -16% | 32 · -28% |
| H6 | 62 · -20% | 109 · -16% | 160 · -11% | 224 · -13% | 249 · -10% | 27 · -17%* |
| D | 56 · -1% | 96 · -9% | 154 · -5% | 223 · -9% | 246 · -10% | 30 · -13% |
| L | 57 · +7% | 89 · -14% | 139 · -12% | 202 · -12% | 238 · -14% | 34 · +26% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 37 · -28% | 54 · -20% | 78 · -19% | 97 · -21% | 100 · -23% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 91 · -10% | 137 · -4% | 193 · +2% | 54 · -26% |
| H6 | 22 · -31%* | 72 · -29% | 114 · -18% | 156 · -7% | 214 · -9% | 62 · -4% |
| D | 23 · -42%* | 75 · -18% | 119 · -12% | 165 · -13% | 217 · -7% | 59 · +0% |
| L | 25 · -54%* | 79 · -16% | 119 · -9% | 170 · -12% | 216 · -6% | 57 · -20% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 23 · +24%* |
| D+fade | 15 · -37%* | 42 · -27% | 61 · -15% | 76 · -22% | 84 · -16% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 129. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.160 (n=125) | -0.007 (n=146) | -0.041 (n=145) | -0.036 (n=137) | -0.037 (n=27) | -0.127 (n=63) |
| spread · B | +0.000 (n=125) | +0.007 (n=149) | -0.034 (n=147) | +0.043 (n=139) | -0.167 (n=24) | +0.000 (n=61) |
| ml · A | -0.002 (n=119) | -0.004 (n=139) | -0.002 (n=144) | -0.000 (n=140) | -0.000 (n=28) | -0.005 (n=69) |
| ml · B | -0.006 (n=130) | -0.002 (n=160) | -0.003 (n=154) | -0.001 (n=139) | -0.005 (n=22) | -0.001 (n=78) |
| total · T | +1.011 (n=91) | +0.325 (n=114) | +0.118 (n=119) | +0.034 (n=119) | -0.143 (n=21) | +0.246 (n=61) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 247 | -0.192 (-0.61) | – | – | – |
| spread · A · D | 276 | -0.121 (-0.45) | – | – | – |
| spread · B · E | 247 | -0.314 (-1.12) | – | – | – |
| spread · B · D | 276 | -0.258 (-0.96) | – | – | – |
| ml · A · E | 247 | – | 0.2209 | 0.2102 | +0.0107 (2.48) |
| ml · A · D | 276 | – | 0.2195 | 0.2098 | +0.0097 (2.10) |
| ml · B · E | 247 | – | 0.2204 | 0.2102 | +0.0102 (2.02) |
| ml · B · D | 276 | – | 0.2197 | 0.2098 | +0.0099 (2.10) |
| total · T · E | 247 | +0.254 (0.76) | – | – | – |
| total · T · D | 276 | -0.213 (-0.71) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._