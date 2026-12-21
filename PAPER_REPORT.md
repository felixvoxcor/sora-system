# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **352** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 52 · +2% | 105 · -4% | 160 · -6% | 237 · -12% | 274 · -8% | 39 · +3% |
| H6 | 60 · -12% | 112 · -10% | 193 · -3% | 274 · -6% | 305 · -6% | 47 · +1% |
| D | 69 · -6% | 121 · -10% | 194 · -4% | 263 · -4% | 315 · -4% | 37 · +3% |
| L | 78 · -22% | 134 · -12% | 187 · +1% | 265 · -0% | 302 · -2% | 47 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 38 · +32% | 52 · +26% | 67 · +12% | 13 · +4%* |
| D+fade | 38 · -20% | 56 · -15% | 77 · -6% | 91 · -6% | 92 · -7% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 65 · -6% | 103 · -4% | 160 · -1% | 234 · -7% | 272 · -3% | 41 · -21% |
| H6 | 84 · +3% | 129 · -2% | 193 · -4% | 270 · -6% | 310 · -7% | 42 · -17% |
| D | 80 · +7% | 131 · +2% | 190 · -1% | 276 · -5% | 323 · -6% | 29 · -21%* |
| L | 75 · -6% | 123 · +3% | 190 · -6% | 246 · -3% | 297 · -6% | 52 · -27% |
| D+conf | 10 · +16%* | 22 · -4%* | 30 · +2% | 51 · -2% | 62 · -1% | 5 · +14%* |
| D+fade | 34 · +12% | 49 · +4% | 74 · -5% | 98 · -13% | 103 · -15% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -16% | 105 · -9% | 158 · -14% | 231 · -7% | 271 · -10% | 41 · +5% |
| H6 | 70 · -23% | 123 · -8% | 182 · -11% | 271 · -8% | 309 · -4% | 43 · -3% |
| D | 71 · -18% | 127 · -14% | 188 · -10% | 271 · -6% | 315 · -4% | 37 · -15% |
| L | 85 · -24% | 131 · -17% | 189 · -6% | 267 · -3% | 306 · -3% | 42 · -1% |
| D+conf | 6 · +31%* | 23 · +47%* | 39 · +37% | 59 · +22% | 71 · +26% | 10 · -38%* |
| D+fade | 47 · -29% | 66 · -26% | 86 · -30% | 113 · -30% | 116 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 64 · -9% | 103 · -14% | 160 · -10% | 237 · -9% | 269 · -11% | 43 · -9% |
| H6 | 82 · -15% | 139 · -12% | 201 · -8% | 279 · -8% | 315 · -7% | 37 · -19% |
| D | 79 · +1% | 129 · -1% | 196 · -1% | 282 · -5% | 315 · -7% | 37 · -5% |
| L | 80 · +3% | 121 · -8% | 184 · -7% | 258 · -8% | 302 · -10% | 46 · +7% |
| D+conf | 10 · +29%* | 17 · +9%* | 32 · -14% | 54 · -0% | 58 · +4% | 17 · -1%* |
| D+fade | 43 · -16% | 65 · -6% | 90 · -9% | 116 · -14% | 120 · -17% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 106 · -10% | 163 · -6% | 234 · -3% | 79 · -30% |
| H6 | 26 · -34%* | 88 · -28% | 140 · -20% | 192 · -11% | 267 · -13% | 85 · +6% |
| D | 29 · -41%* | 91 · -22% | 143 · -13% | 204 · -18% | 276 · -11% | 76 · -2% |
| L | 31 · -57% | 94 · -19% | 143 · -11% | 207 · -14% | 280 · -11% | 69 · -17% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 26 · +17%* |
| D+fade | 20 · -43%* | 52 · -30% | 75 · -19% | 98 · -28% | 112 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.069 (n=160) | -0.005 (n=193) | -0.010 (n=194) | -0.005 (n=187) | -0.132 (n=38) | +0.013 (n=77) |
| spread · B | +0.062 (n=160) | +0.088 (n=193) | +0.037 (n=190) | +0.074 (n=190) | -0.200 (n=30) | +0.041 (n=74) |
| ml · A | -0.002 (n=158) | -0.003 (n=182) | -0.002 (n=188) | -0.000 (n=189) | -0.001 (n=39) | -0.004 (n=86) |
| ml · B | -0.005 (n=160) | -0.000 (n=201) | -0.001 (n=196) | -0.000 (n=184) | -0.002 (n=32) | -0.001 (n=90) |
| total · T | +0.915 (n=106) | +0.243 (n=140) | +0.084 (n=143) | -0.007 (n=143) | -0.087 (n=23) | +0.200 (n=75) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 313 | -0.009 (-0.03) | – | – | – |
| spread · A · D | 352 | +0.030 (0.13) | – | – | – |
| spread · B · E | 313 | -0.032 (-0.13) | – | – | – |
| spread · B · D | 352 | +0.061 (0.26) | – | – | – |
| ml · A · E | 312 | – | 0.2223 | 0.2135 | +0.0088 (2.22) |
| ml · A · D | 352 | – | 0.2237 | 0.2148 | +0.0089 (2.08) |
| ml · B · E | 312 | – | 0.2220 | 0.2135 | +0.0085 (1.86) |
| ml · B · D | 352 | – | 0.2233 | 0.2148 | +0.0085 (1.95) |
| total · T · E | 313 | +0.009 (0.03) | – | – | – |
| total · T · D | 352 | -0.446 (-1.72) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._