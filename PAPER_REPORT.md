# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **300** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -2% | 86 · -11% | 136 · -11% | 199 · -18% | 235 · -13% | 34 · -5% |
| H6 | 45 · -20% | 92 · -18% | 162 · -7% | 231 · -10% | 258 · -9% | 42 · -5% |
| D | 53 · -18% | 102 · -14% | 161 · -5% | 219 · -7% | 266 · -6% | 34 · +1% |
| L | 60 · -34% | 107 · -15% | 150 · -4% | 219 · -2% | 254 · -3% | 43 · -20% |
| D+conf | 7 · +8%* | 17 · +24%* | 30 · +35% | 44 · +26% | 58 · +13% | 12 · -4%* |
| D+fade | 31 · -26% | 49 · -19% | 68 · -8% | 81 · -9% | 82 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -22% | 89 · -12% | 139 · -7% | 208 · -12% | 238 · -8% | 31 · -26% |
| H6 | 68 · -5% | 109 · -10% | 162 · -10% | 233 · -9% | 267 · -9% | 33 · -30% |
| D | 63 · -3% | 109 · -8% | 160 · -6% | 233 · -9% | 275 · -9% | 25 · -24%* |
| L | 58 · -18% | 101 · -6% | 157 · -12% | 209 · -8% | 253 · -10% | 44 · -31% |
| D+conf | 8 · -4%* | 19 · -20%* | 27 · -8%* | 45 · -11% | 56 · -8% | 5 · +14%* |
| D+fade | 27 · -2%* | 42 · -5% | 64 · -8% | 84 · -17% | 89 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -31% | 87 · -14% | 130 · -15% | 196 · -12% | 233 · -14% | 36 · +11% |
| H6 | 57 · -32% | 103 · -13% | 152 · -15% | 232 · -7% | 263 · -5% | 37 · -4% |
| D | 57 · -33% | 108 · -20% | 156 · -12% | 229 · -6% | 266 · -5% | 34 · -25% |
| L | 70 · -34% | 107 · -23% | 154 · -9% | 223 · -2% | 259 · -3% | 37 · -8% |
| D+conf | 4 · -5%* | 20 · +40%* | 31 · +40% | 48 · +24% | 59 · +21% | 8 · -67%* |
| D+fade | 40 · -34% | 58 · -28% | 74 · -33% | 99 · -32% | 101 · -31% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -14% | 90 · -19% | 143 · -15% | 208 · -14% | 234 · -14% | 35 · -27% |
| H6 | 68 · -21% | 118 · -15% | 173 · -12% | 242 · -13% | 269 · -10% | 31 · -12% |
| D | 63 · -5% | 106 · -10% | 168 · -6% | 241 · -9% | 268 · -10% | 32 · -7% |
| L | 65 · -0% | 98 · -13% | 155 · -12% | 223 · -12% | 260 · -14% | 36 · +24% |
| D+conf | 5 · +52%* | 11 · -4%* | 26 · -25%* | 44 · -14% | 48 · -8% | 17 · -1%* |
| D+fade | 37 · -28% | 56 · -15% | 80 · -15% | 102 · -19% | 105 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 69 · -17% | 96 · -11% | 144 · -6% | 207 · -3% | 62 · -32% |
| H6 | 26 · -34%* | 78 · -29% | 123 · -21% | 167 · -10% | 230 · -13% | 70 · -2% |
| D | 27 · -43%* | 81 · -20% | 126 · -12% | 177 · -16% | 234 · -10% | 66 · -5% |
| L | 29 · -54%* | 84 · -16% | 127 · -10% | 182 · -15% | 235 · -10% | 62 · -20% |
| D+conf | 3 · +28%* | 11 · +21%* | 22 · +13%* | 36 · +17% | 49 · +25% | 25 · +14%* |
| D+fade | 18 · -47%* | 46 · -33% | 65 · -21% | 83 · -29% | 93 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 131. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.169 (n=136) | +0.012 (n=162) | -0.012 (n=161) | -0.027 (n=150) | -0.033 (n=30) | -0.044 (n=68) |
| spread · B | +0.029 (n=139) | +0.019 (n=162) | -0.019 (n=160) | +0.051 (n=157) | -0.148 (n=27) | +0.016 (n=64) |
| ml · A | -0.001 (n=130) | -0.003 (n=152) | -0.002 (n=156) | -0.000 (n=154) | +0.000 (n=31) | -0.004 (n=74) |
| ml · B | -0.006 (n=143) | -0.001 (n=173) | -0.002 (n=168) | -0.000 (n=155) | -0.002 (n=26) | -0.001 (n=80) |
| total · T | +0.958 (n=96) | +0.301 (n=123) | +0.111 (n=126) | +0.016 (n=127) | -0.136 (n=22) | +0.246 (n=65) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 269 | -0.198 (-0.63) | – | – | – |
| spread · A · D | 300 | -0.150 (-0.56) | – | – | – |
| spread · B · E | 269 | -0.278 (-1.01) | – | – | – |
| spread · B · D | 300 | -0.237 (-0.90) | – | – | – |
| ml · A · E | 269 | – | 0.2266 | 0.2151 | +0.0115 (2.77) |
| ml · A · D | 300 | – | 0.2240 | 0.2133 | +0.0107 (2.41) |
| ml · B · E | 269 | – | 0.2266 | 0.2151 | +0.0115 (2.30) |
| ml · B · D | 300 | – | 0.2249 | 0.2133 | +0.0116 (2.48) |
| total · T · E | 269 | +0.077 (0.24) | – | – | – |
| total · T · D | 300 | -0.336 (-1.19) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._