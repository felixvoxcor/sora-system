# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **395** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 115 · -4% | 179 · -4% | 266 · -10% | 307 · -6% | 42 · -5% |
| H6 | 65 · -16% | 124 · -10% | 213 · -4% | 307 · -5% | 344 · -5% | 51 · -3% |
| D | 75 · -8% | 134 · -9% | 217 · -3% | 297 · -4% | 355 · -4% | 40 · -0% |
| L | 85 · -22% | 148 · -10% | 206 · +2% | 296 · -1% | 340 · -2% | 52 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 14 · +10%* |
| D+fade | 42 · -23% | 62 · -14% | 87 · -9% | 104 · -9% | 105 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -9% | 119 · -4% | 182 · -0% | 264 · -6% | 305 · -2% | 44 · -26% |
| H6 | 98 · +0% | 149 · -3% | 220 · -4% | 307 · -5% | 352 · -6% | 43 · -15% |
| D | 94 · +3% | 150 · -1% | 216 · -3% | 312 · -5% | 363 · -6% | 32 · -17% |
| L | 88 · -7% | 143 · -0% | 218 · -8% | 281 · -4% | 335 · -6% | 57 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 39 · +2% | 57 · -4% | 86 · -10% | 111 · -15% | 118 · -16% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -21% | 116 · -16% | 182 · -13% | 260 · -7% | 301 · -10% | 47 · -2% |
| H6 | 75 · -26% | 136 · -8% | 206 · -11% | 303 · -9% | 348 · -7% | 47 · +7% |
| D | 76 · -17% | 142 · -12% | 213 · -10% | 306 · -8% | 355 · -7% | 40 · -14% |
| L | 93 · -18% | 148 · -13% | 212 · -5% | 302 · -5% | 347 · -5% | 44 · -0% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 66 · +14% | 79 · +19% | 11 · -44%* |
| D+fade | 50 · -26% | 74 · -16% | 96 · -23% | 126 · -27% | 130 · -26% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -8% | 118 · -13% | 185 · -8% | 265 · -8% | 302 · -10% | 46 · -5% |
| H6 | 96 · -13% | 157 · -12% | 228 · -7% | 314 · -7% | 352 · -7% | 43 · -19% |
| D | 93 · -3% | 146 · -4% | 222 · -1% | 315 · -6% | 354 · -8% | 41 · +12% |
| L | 94 · -1% | 138 · -11% | 212 · -8% | 293 · -7% | 341 · -10% | 50 · +9% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 67 · +4% | 17 · -1%* |
| D+fade | 49 · -10% | 73 · -2% | 102 · -5% | 129 · -10% | 134 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 174 · -5% | 258 · -1% | 91 · -20% |
| H6 | 26 · -34%* | 93 · -24% | 149 · -17% | 210 · -10% | 299 · -13% | 96 · +2% |
| D | 29 · -41%* | 100 · -16% | 157 · -10% | 224 · -16% | 303 · -10% | 92 · -13% |
| L | 32 · -58% | 102 · -14% | 159 · -9% | 228 · -14% | 310 · -11% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 29 · +18%* |
| D+fade | 20 · -43%* | 59 · -22% | 84 · -14% | 110 · -24% | 124 · -20% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.106 (n=179) | +0.033 (n=213) | +0.018 (n=217) | +0.000 (n=206) | -0.175 (n=40) | +0.023 (n=87) |
| spread · B | +0.016 (n=182) | +0.114 (n=220) | +0.032 (n=216) | +0.087 (n=218) | -0.364 (n=33) | +0.047 (n=86) |
| ml · A | -0.002 (n=182) | -0.003 (n=206) | -0.001 (n=213) | +0.000 (n=212) | -0.002 (n=42) | -0.003 (n=96) |
| ml · B | -0.006 (n=185) | -0.001 (n=228) | -0.001 (n=222) | +0.000 (n=212) | -0.005 (n=38) | -0.001 (n=102) |
| total · T | +0.973 (n=110) | +0.242 (n=149) | +0.089 (n=157) | +0.031 (n=159) | +0.038 (n=26) | +0.179 (n=84) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 349 | +0.013 (0.05) | – | – | – |
| spread · A · D | 395 | -0.005 (-0.02) | – | – | – |
| spread · B · E | 349 | +0.027 (0.11) | – | – | – |
| spread · B · D | 395 | +0.000 (0.00) | – | – | – |
| ml · A · E | 348 | – | 0.2234 | 0.2137 | +0.0097 (2.57) |
| ml · A · D | 395 | – | 0.2245 | 0.2144 | +0.0101 (2.49) |
| ml · B · E | 348 | – | 0.2218 | 0.2137 | +0.0081 (1.82) |
| ml · B · D | 395 | – | 0.2229 | 0.2144 | +0.0085 (2.03) |
| total · T · E | 349 | +0.070 (0.23) | – | – | – |
| total · T · D | 395 | -0.425 (-1.67) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._