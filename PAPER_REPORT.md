# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **249** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 30 · +2% | 69 · -0% | 109 · -7% | 164 · -17% | 190 · -14% | 30 · -5% |
| H6 | 35 · -13% | 74 · -13% | 132 · -5% | 193 · -8% | 212 · -7% | 37 · -2% |
| D | 43 · -7% | 81 · -9% | 130 · -3% | 182 · -5% | 219 · -3% | 30 · +2% |
| L | 47 · -23% | 85 · -10% | 122 · -0% | 178 · +2% | 208 · -0% | 38 · -29% |
| D+conf | 5 · +14%* | 12 · +12%* | 24 · +36%* | 37 · +30% | 48 · +16% | 12 · -4%* |
| D+fade | 25 · -17%* | 40 · -15% | 56 · -9% | 67 · -9% | 68 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -24% | 68 · -13% | 109 · -5% | 169 · -13% | 195 · -9% | 25 · -31%* |
| H6 | 51 · -4% | 84 · -5% | 130 · -9% | 192 · -10% | 222 · -9% | 27 · -36%* |
| D | 47 · +1% | 84 · -0% | 132 · -2% | 194 · -8% | 231 · -8% | 18 · -36%* |
| L | 42 · -9% | 78 · -0% | 123 · -9% | 169 · -4% | 208 · -8% | 38 · -25% |
| D+conf | 5 · -23%* | 12 · -5%* | 20 · +5%* | 37 · -2% | 48 · -0% | 2 · -100%* |
| D+fade | 21 · -0%* | 33 · -2% | 54 · -9% | 69 · -18% | 72 · -21% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -23% | 69 · -9% | 104 · -8% | 160 · -10% | 194 · -13% | 26 · +2%* |
| H6 | 47 · -23% | 87 · -10% | 125 · -11% | 196 · -3% | 219 · -4% | 30 · -1% |
| D | 47 · -24% | 89 · -14% | 128 · -8% | 186 · -2% | 219 · -4% | 30 · -31% |
| L | 57 · -25% | 88 · -15% | 124 · -6% | 180 · +2% | 211 · -3% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 26 · +31%* | 41 · +22% | 52 · +19% | 8 · -67%* |
| D+fade | 32 · -25% | 49 · -20% | 62 · -31% | 80 · -29% | 82 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -10% | 70 · -18% | 112 · -13% | 170 · -14% | 190 · -14% | 30 · -23% |
| H6 | 53 · -24% | 93 · -14% | 143 · -8% | 201 · -12% | 223 · -7% | 26 · -24%* |
| D | 48 · -3% | 83 · -9% | 138 · -3% | 203 · -7% | 220 · -7% | 29 · -19%* |
| L | 49 · +5% | 75 · -13% | 125 · -12% | 183 · -11% | 214 · -13% | 31 · +33% |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 16 · -6%* |
| D+fade | 33 · -41% | 47 · -27% | 68 · -21% | 85 · -21% | 86 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 62 · -14% | 84 · -9% | 125 · -5% | 172 · -0% | 48 · -32% |
| H6 | 21 · -28%* | 66 · -28% | 105 · -17% | 140 · -7% | 192 · -10% | 57 · +1% |
| D | 20 · -33%* | 70 · -18% | 109 · -10% | 151 · -13% | 196 · -6% | 53 · +8% |
| L | 20 · -42%* | 71 · -14% | 109 · -7% | 156 · -12% | 195 · -6% | 51 · -22% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 43 · +25% | 21 · +27%* |
| D+fade | 13 · -27%* | 38 · -29% | 55 · -17% | 68 · -24% | 74 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.229 (n=109) | +0.068 (n=132) | +0.008 (n=130) | -0.041 (n=122) | -0.042 (n=24) | -0.071 (n=56) |
| spread · B | +0.064 (n=109) | +0.000 (n=130) | -0.030 (n=132) | +0.033 (n=123) | -0.200 (n=20) | +0.037 (n=54) |
| ml · A | +0.001 (n=104) | -0.002 (n=125) | -0.001 (n=128) | +0.000 (n=124) | +0.003 (n=26) | -0.004 (n=62) |
| ml · B | -0.005 (n=112) | -0.002 (n=143) | -0.003 (n=138) | -0.001 (n=125) | -0.004 (n=20) | -0.001 (n=68) |
| total · T | +0.988 (n=84) | +0.381 (n=105) | +0.138 (n=109) | +0.000 (n=109) | -0.143 (n=21) | +0.273 (n=55) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 220 | -0.152 (-0.44) | – | – | – |
| spread · A · D | 249 | -0.061 (-0.21) | – | – | – |
| spread · B · E | 220 | -0.349 (-1.13) | – | – | – |
| spread · B · D | 249 | -0.245 (-0.83) | – | – | – |
| ml · A · E | 220 | – | 0.2197 | 0.2106 | +0.0091 (2.02) |
| ml · A · D | 249 | – | 0.2183 | 0.2106 | +0.0078 (1.60) |
| ml · B · E | 220 | – | 0.2188 | 0.2106 | +0.0082 (1.55) |
| ml · B · D | 249 | – | 0.2184 | 0.2106 | +0.0079 (1.62) |
| total · T · E | 220 | +0.196 (0.56) | – | – | – |
| total · T · D | 249 | -0.224 (-0.71) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._