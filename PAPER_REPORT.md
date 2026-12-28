# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **406** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 60 · -2% | 121 · -4% | 185 · -4% | 274 · -9% | 316 · -5% | 44 · -0% |
| H6 | 71 · -15% | 130 · -10% | 221 · -3% | 317 · -4% | 354 · -4% | 52 · -1% |
| D | 81 · -8% | 141 · -8% | 227 · -2% | 307 · -3% | 365 · -3% | 41 · +2% |
| L | 91 · -21% | 154 · -10% | 215 · +3% | 306 · +0% | 351 · -1% | 52 · -19% |
| D+conf | 9 · +6%* | 20 · +15%* | 42 · +29% | 58 · +23% | 76 · +9% | 14 · +10%* |
| D+fade | 46 · -22% | 67 · -12% | 94 · -5% | 111 · -6% | 112 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 82 · -10% | 124 · -5% | 189 · -1% | 275 · -6% | 316 · -2% | 44 · -26% |
| H6 | 101 · -1% | 155 · -4% | 227 · -4% | 317 · -5% | 362 · -6% | 44 · -17% |
| D | 96 · +3% | 155 · -2% | 222 · -3% | 320 · -5% | 372 · -6% | 34 · -11% |
| L | 89 · -8% | 147 · -2% | 224 · -8% | 289 · -5% | 343 · -6% | 60 · -21% |
| D+conf | 11 · +5%* | 25 · -16%* | 34 · -10% | 58 · -7% | 69 · -6% | 6 · +27%* |
| D+fade | 40 · -0% | 60 · -5% | 90 · -9% | 115 · -14% | 122 · -16% | 3 · -37%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · -20% | 121 · -16% | 187 · -13% | 268 · -6% | 312 · -8% | 47 · -2% |
| H6 | 81 · -16% | 142 · -3% | 214 · -7% | 313 · -6% | 358 · -4% | 48 · +8% |
| D | 81 · -5% | 150 · -6% | 223 · -5% | 316 · -5% | 365 · -4% | 41 · -12% |
| L | 98 · -8% | 155 · -7% | 221 · -1% | 312 · -2% | 357 · -2% | 45 · -2% |
| D+conf | 7 · +12%* | 27 · +26%* | 44 · +21% | 68 · +11% | 81 · +16% | 12 · -35%* |
| D+fade | 53 · -13% | 79 · -5% | 102 · -13% | 132 · -19% | 136 · -19% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 81 · -8% | 123 · -13% | 194 · -8% | 274 · -8% | 312 · -10% | 47 · -7% |
| H6 | 99 · -15% | 164 · -11% | 236 · -7% | 322 · -7% | 362 · -7% | 44 · -17% |
| D | 95 · -5% | 151 · -6% | 228 · -2% | 322 · -6% | 363 · -9% | 43 · +19% |
| L | 95 · -2% | 143 · -13% | 217 · -9% | 301 · -9% | 350 · -11% | 52 · +16% |
| D+conf | 14 · +2%* | 22 · -10%* | 40 · -21% | 64 · -4% | 70 · -1% | 17 · -1%* |
| D+fade | 50 · -12% | 76 · -4% | 106 · -5% | 133 · -11% | 139 · -15% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 24 · -12%* | 76 · -17% | 113 · -12% | 181 · -6% | 265 · -2% | 95 · -17% |
| H6 | 28 · -39%* | 97 · -23% | 154 · -16% | 216 · -10% | 310 · -13% | 96 · +2% |
| D | 30 · -36% | 104 · -14% | 162 · -9% | 233 · -15% | 314 · -9% | 92 · -13% |
| L | 33 · -53% | 106 · -12% | 164 · -7% | 237 · -12% | 321 · -10% | 82 · -16% |
| D+conf | 3 · +28%* | 12 · +27%* | 26 · +10%* | 43 · +11% | 60 · +18% | 29 · +18%* |
| D+fade | 21 · -37%* | 63 · -18% | 89 · -12% | 117 · -20% | 131 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 136. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.097 (n=185) | +0.032 (n=221) | +0.026 (n=227) | +0.000 (n=215) | -0.167 (n=42) | +0.043 (n=94) |
| spread · B | +0.053 (n=189) | +0.115 (n=227) | +0.041 (n=222) | +0.085 (n=224) | -0.353 (n=34) | +0.067 (n=90) |
| ml · A | -0.002 (n=187) | -0.002 (n=214) | -0.001 (n=223) | +0.000 (n=221) | -0.002 (n=44) | -0.002 (n=102) |
| ml · B | -0.005 (n=194) | -0.001 (n=236) | -0.001 (n=228) | +0.000 (n=217) | -0.004 (n=40) | -0.000 (n=106) |
| total · T | +0.920 (n=113) | +0.240 (n=154) | +0.093 (n=162) | +0.030 (n=164) | +0.038 (n=26) | +0.180 (n=89) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 360 | +0.052 (0.20) | – | – | – |
| spread · A · D | 406 | +0.134 (0.61) | – | – | – |
| spread · B · E | 360 | +0.012 (0.05) | – | – | – |
| spread · B · D | 406 | -0.006 (-0.03) | – | – | – |
| ml · A · E | 359 | – | 0.2221 | 0.2132 | +0.0090 (2.36) |
| ml · A · D | 406 | – | 0.2233 | 0.2148 | +0.0085 (2.06) |
| ml · B · E | 359 | – | 0.2220 | 0.2132 | +0.0088 (1.98) |
| ml · B · D | 406 | – | 0.2237 | 0.2148 | +0.0089 (2.16) |
| total · T · E | 360 | +0.090 (0.30) | – | – | – |
| total · T · D | 406 | -0.349 (-1.41) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._