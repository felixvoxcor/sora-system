# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **392** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -3% | 115 · -4% | 178 · -5% | 264 · -10% | 305 · -7% | 42 · -5% |
| H6 | 65 · -16% | 124 · -10% | 212 · -4% | 305 · -6% | 341 · -6% | 51 · -3% |
| D | 75 · -8% | 133 · -10% | 216 · -4% | 295 · -5% | 352 · -5% | 40 · -0% |
| L | 85 · -22% | 148 · -10% | 205 · +1% | 295 · -1% | 338 · -2% | 51 · -21% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 74 · +9% | 14 · +10%* |
| D+fade | 42 · -23% | 61 · -16% | 86 · -10% | 103 · -10% | 104 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -9% | 119 · -4% | 182 · -0% | 262 · -7% | 303 · -2% | 44 · -26% |
| H6 | 98 · +0% | 149 · -3% | 220 · -4% | 304 · -6% | 349 · -6% | 43 · -15% |
| D | 94 · +3% | 150 · -1% | 215 · -3% | 309 · -6% | 360 · -6% | 32 · -17% |
| L | 88 · -7% | 143 · -0% | 218 · -8% | 279 · -5% | 332 · -6% | 57 · -27% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 39 · +2% | 57 · -4% | 85 · -11% | 110 · -16% | 117 · -17% | 2 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -21% | 116 · -16% | 181 · -14% | 258 · -7% | 299 · -11% | 47 · -2% |
| H6 | 75 · -26% | 135 · -8% | 205 · -11% | 301 · -9% | 345 · -8% | 47 · +7% |
| D | 76 · -17% | 141 · -13% | 212 · -10% | 304 · -9% | 352 · -8% | 40 · -14% |
| L | 93 · -18% | 147 · -14% | 211 · -6% | 300 · -6% | 344 · -6% | 44 · -0% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 78 · +19% | 11 · -44%* |
| D+fade | 50 · -26% | 73 · -17% | 95 · -24% | 125 · -27% | 129 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 77 · -8% | 118 · -13% | 184 · -8% | 263 · -8% | 300 · -10% | 46 · -5% |
| H6 | 96 · -13% | 157 · -12% | 227 · -7% | 311 · -8% | 349 · -7% | 43 · -19% |
| D | 93 · -3% | 146 · -4% | 221 · -1% | 313 · -6% | 351 · -8% | 41 · +12% |
| L | 94 · -1% | 138 · -11% | 211 · -8% | 291 · -8% | 339 · -10% | 49 · +11% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 49 · -10% | 73 · -2% | 101 · -5% | 128 · -11% | 133 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 110 · -12% | 173 · -5% | 256 · -1% | 91 · -20% |
| H6 | 26 · -34%* | 93 · -24% | 149 · -17% | 207 · -11% | 296 · -13% | 96 · +2% |
| D | 29 · -41%* | 100 · -16% | 157 · -10% | 224 · -16% | 301 · -10% | 91 · -12% |
| L | 32 · -58% | 102 · -14% | 159 · -9% | 227 · -13% | 307 · -11% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 41 · +12% | 57 · +21% | 29 · +18%* |
| D+fade | 20 · -43%* | 59 · -22% | 84 · -14% | 110 · -24% | 124 · -20% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.107 (n=178) | +0.033 (n=212) | +0.014 (n=216) | +0.000 (n=205) | -0.175 (n=40) | +0.012 (n=86) |
| spread · B | +0.016 (n=182) | +0.114 (n=220) | +0.028 (n=215) | +0.087 (n=218) | -0.364 (n=33) | +0.035 (n=85) |
| ml · A | -0.002 (n=181) | -0.003 (n=205) | -0.001 (n=212) | -0.000 (n=211) | -0.002 (n=42) | -0.003 (n=95) |
| ml · B | -0.006 (n=184) | -0.001 (n=227) | -0.001 (n=221) | +0.000 (n=211) | -0.005 (n=38) | -0.001 (n=101) |
| total · T | +0.973 (n=110) | +0.242 (n=149) | +0.089 (n=157) | +0.031 (n=159) | +0.038 (n=26) | +0.179 (n=84) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 347 | +0.011 (0.04) | – | – | – |
| spread · A · D | 392 | -0.007 (-0.03) | – | – | – |
| spread · B · E | 347 | +0.026 (0.11) | – | – | – |
| spread · B · D | 392 | -0.001 (-0.00) | – | – | – |
| ml · A · E | 346 | – | 0.2240 | 0.2139 | +0.0101 (2.65) |
| ml · A · D | 392 | – | 0.2251 | 0.2146 | +0.0105 (2.57) |
| ml · B · E | 346 | – | 0.2223 | 0.2139 | +0.0084 (1.88) |
| ml · B · D | 392 | – | 0.2234 | 0.2146 | +0.0088 (2.09) |
| total · T · E | 347 | +0.082 (0.28) | – | – | – |
| total · T · D | 392 | -0.418 (-1.65) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._