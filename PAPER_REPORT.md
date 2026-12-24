# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **384** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 56 · -2% | 114 · -3% | 175 · -4% | 259 · -11% | 299 · -7% | 42 · -5% |
| H6 | 64 · -14% | 122 · -10% | 209 · -3% | 299 · -6% | 334 · -7% | 50 · -5% |
| D | 74 · -7% | 131 · -10% | 212 · -4% | 289 · -5% | 345 · -6% | 39 · -2% |
| L | 83 · -22% | 145 · -11% | 202 · +1% | 290 · -1% | 331 · -3% | 50 · -24% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 13 · +4%* |
| D+fade | 41 · -21% | 60 · -15% | 85 · -9% | 101 · -10% | 102 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 75 · -9% | 117 · -4% | 178 · -0% | 257 · -7% | 297 · -3% | 44 · -26% |
| H6 | 96 · +0% | 147 · -3% | 217 · -5% | 298 · -7% | 342 · -7% | 42 · -17% |
| D | 92 · +4% | 147 · -2% | 212 · -4% | 304 · -7% | 354 · -7% | 30 · -24% |
| L | 86 · -7% | 141 · -0% | 215 · -7% | 272 · -5% | 325 · -6% | 56 · -26% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 38 · +5% | 56 · -2% | 84 · -10% | 108 · -16% | 115 · -18% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 59 · -20% | 114 · -14% | 177 · -14% | 253 · -8% | 294 · -11% | 46 · +0% |
| H6 | 74 · -25% | 134 · -8% | 201 · -11% | 295 · -10% | 339 · -8% | 45 · +0% |
| D | 75 · -16% | 139 · -14% | 207 · -11% | 298 · -9% | 346 · -8% | 38 · -17% |
| L | 90 · -22% | 144 · -17% | 207 · -8% | 295 · -7% | 337 · -7% | 43 · -4% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 78 · +19% | 11 · -44%* |
| D+fade | 49 · -24% | 71 · -18% | 93 · -25% | 122 · -28% | 126 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 75 · -9% | 116 · -14% | 179 · -9% | 258 · -9% | 295 · -11% | 45 · -3% |
| H6 | 94 · -14% | 155 · -12% | 223 · -8% | 305 · -9% | 343 · -8% | 41 · -15% |
| D | 91 · -4% | 144 · -4% | 217 · -3% | 308 · -7% | 345 · -9% | 39 · +3% |
| L | 92 · -2% | 136 · -12% | 207 · -9% | 285 · -8% | 332 · -10% | 48 · +10% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 47 · -11% | 71 · -3% | 99 · -6% | 125 · -11% | 130 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 75 · -19% | 109 · -13% | 170 · -7% | 253 · -2% | 88 · -22% |
| H6 | 26 · -34%* | 90 · -28% | 145 · -20% | 203 · -13% | 290 · -14% | 94 · +4% |
| D | 29 · -41%* | 96 · -20% | 152 · -13% | 219 · -19% | 296 · -12% | 88 · -11% |
| L | 32 · -58% | 98 · -18% | 154 · -12% | 222 · -16% | 301 · -12% | 80 · -19% |
| D+conf | 3 · +28%* | 11 · +21%* | 25 · +7%* | 40 · +10% | 56 · +19% | 28 · +16%* |
| D+fade | 20 · -43%* | 57 · -26% | 82 · -16% | 108 · -26% | 122 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.120 (n=175) | +0.019 (n=209) | +0.019 (n=212) | -0.005 (n=202) | -0.175 (n=40) | +0.012 (n=85) |
| spread · B | +0.051 (n=178) | +0.111 (n=217) | +0.028 (n=212) | +0.084 (n=215) | -0.364 (n=33) | +0.036 (n=84) |
| ml · A | -0.002 (n=177) | -0.003 (n=201) | -0.001 (n=207) | -0.000 (n=207) | -0.002 (n=42) | -0.003 (n=93) |
| ml · B | -0.005 (n=179) | -0.001 (n=223) | -0.001 (n=217) | +0.000 (n=207) | -0.005 (n=38) | -0.001 (n=99) |
| total · T | +0.954 (n=109) | +0.248 (n=145) | +0.092 (n=152) | +0.026 (n=154) | -0.040 (n=25) | +0.195 (n=82) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 341 | +0.016 (0.06) | – | – | – |
| spread · A · D | 384 | +0.000 (0.00) | – | – | – |
| spread · B · E | 341 | +0.038 (0.16) | – | – | – |
| spread · B · D | 384 | -0.006 (-0.03) | – | – | – |
| ml · A · E | 340 | – | 0.2231 | 0.2132 | +0.0099 (2.59) |
| ml · A · D | 384 | – | 0.2235 | 0.2132 | +0.0103 (2.53) |
| ml · B · E | 340 | – | 0.2216 | 0.2132 | +0.0084 (1.90) |
| ml · B · D | 384 | – | 0.2223 | 0.2132 | +0.0092 (2.19) |
| total · T · E | 341 | +0.027 (0.09) | – | – | – |
| total · T · D | 384 | -0.487 (-1.90) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._