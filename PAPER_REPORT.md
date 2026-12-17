# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **326** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 47 · -3% | 98 · -9% | 151 · -10% | 219 · -16% | 255 · -12% | 37 · -2% |
| H6 | 54 · -13% | 103 · -14% | 179 · -7% | 254 · -10% | 282 · -10% | 44 · -5% |
| D | 63 · -12% | 113 · -13% | 180 · -6% | 242 · -7% | 290 · -7% | 36 · +0% |
| L | 70 · -27% | 122 · -16% | 171 · -3% | 243 · -3% | 278 · -4% | 45 · -19% |
| D+conf | 8 · +19%* | 19 · +21%* | 35 · +32% | 49 · +26% | 63 · +13% | 12 · -4%* |
| D+fade | 34 · -27% | 52 · -20% | 72 · -11% | 85 · -11% | 86 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 61 · -13% | 98 · -7% | 149 · -3% | 223 · -8% | 257 · -5% | 35 · -24% |
| H6 | 75 · +1% | 120 · -4% | 179 · -4% | 253 · -5% | 289 · -6% | 37 · -27% |
| D | 71 · +5% | 119 · -1% | 175 · -1% | 254 · -5% | 298 · -6% | 28 · -18%* |
| L | 66 · -8% | 111 · +1% | 173 · -7% | 228 · -4% | 275 · -7% | 48 · -29% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 48 · -4% | 59 · -3% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 67 · -10% | 90 · -18% | 95 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 50 · -24% | 97 · -11% | 148 · -14% | 215 · -11% | 254 · -14% | 38 · +9% |
| H6 | 65 · -24% | 113 · -10% | 169 · -13% | 254 · -7% | 286 · -6% | 40 · -11% |
| D | 65 · -27% | 119 · -17% | 174 · -12% | 252 · -7% | 291 · -6% | 35 · -27% |
| L | 78 · -31% | 118 · -22% | 172 · -10% | 247 · -5% | 284 · -5% | 38 · -7% |
| D+conf | 6 · +31%* | 23 · +47%* | 36 · +41% | 56 · +24% | 67 · +22% | 9 · -71%* |
| D+fade | 43 · -35% | 62 · -30% | 81 · -35% | 107 · -34% | 110 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 61 · -12% | 99 · -15% | 153 · -13% | 223 · -13% | 252 · -14% | 40 · -15% |
| H6 | 74 · -19% | 129 · -14% | 189 · -9% | 262 · -10% | 291 · -8% | 35 · -14% |
| D | 71 · -2% | 117 · -6% | 183 · -3% | 261 · -7% | 292 · -9% | 34 · -1% |
| L | 71 · +0% | 108 · -12% | 168 · -9% | 241 · -11% | 283 · -13% | 39 · +20% |
| D+conf | 10 · +29%* | 16 · -0%* | 31 · -20% | 50 · -11% | 54 · -5% | 17 · -1%* |
| D+fade | 38 · -26% | 60 · -11% | 85 · -13% | 110 · -17% | 114 · -20% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 72 · -18% | 102 · -12% | 156 · -6% | 222 · -3% | 70 · -26% |
| H6 | 26 · -34%* | 83 · -29% | 133 · -20% | 181 · -9% | 249 · -12% | 77 · +4% |
| D | 29 · -41%* | 85 · -21% | 137 · -12% | 192 · -15% | 255 · -8% | 71 · -6% |
| L | 30 · -55% | 88 · -18% | 137 · -10% | 199 · -14% | 257 · -8% | 66 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 52 · +25% | 26 · +17%* |
| D+fade | 20 · -43%* | 48 · -32% | 71 · -19% | 90 · -26% | 102 · -20% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 133. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.126 (n=151) | +0.011 (n=179) | -0.017 (n=180) | -0.023 (n=171) | -0.171 (n=35) | +0.000 (n=72) |
| spread · B | +0.047 (n=149) | +0.028 (n=179) | +0.000 (n=175) | +0.064 (n=173) | -0.241 (n=29) | +0.015 (n=67) |
| ml · A | -0.000 (n=148) | -0.003 (n=169) | -0.002 (n=174) | -0.001 (n=172) | -0.002 (n=36) | -0.004 (n=81) |
| ml · B | -0.004 (n=153) | -0.002 (n=189) | -0.001 (n=183) | -0.000 (n=168) | -0.002 (n=31) | -0.002 (n=85) |
| total · T | +0.990 (n=102) | +0.301 (n=133) | +0.109 (n=137) | +0.007 (n=137) | -0.087 (n=23) | +0.268 (n=71) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 292 | -0.088 (-0.30) | – | – | – |
| spread · A · D | 326 | -0.064 (-0.25) | – | – | – |
| spread · B · E | 292 | -0.144 (-0.54) | – | – | – |
| spread · B · D | 326 | -0.036 (-0.14) | – | – | – |
| ml · A · E | 292 | – | 0.2223 | 0.2123 | +0.0101 (2.47) |
| ml · A · D | 326 | – | 0.2221 | 0.2120 | +0.0101 (2.33) |
| ml · B · E | 292 | – | 0.2220 | 0.2123 | +0.0097 (2.04) |
| ml · B · D | 326 | – | 0.2217 | 0.2120 | +0.0097 (2.17) |
| total · T · E | 292 | +0.071 (0.23) | – | – | – |
| total · T · D | 326 | -0.333 (-1.24) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._