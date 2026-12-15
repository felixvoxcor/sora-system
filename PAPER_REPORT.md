# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **309** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · +2% | 92 · -7% | 143 · -9% | 206 · -17% | 242 · -12% | 35 · -2% |
| H6 | 50 · -13% | 97 · -14% | 170 · -6% | 239 · -9% | 266 · -8% | 43 · -3% |
| D | 58 · -11% | 107 · -11% | 168 · -4% | 227 · -6% | 274 · -5% | 35 · +3% |
| L | 64 · -26% | 113 · -12% | 157 · -2% | 227 · -1% | 262 · -3% | 44 · -18% |
| D+conf | 8 · +19%* | 18 · +28%* | 32 · +38% | 46 · +29% | 60 · +15% | 12 · -4%* |
| D+fade | 33 · -25% | 51 · -18% | 70 · -8% | 83 · -9% | 84 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 57 · -17% | 92 · -9% | 142 · -5% | 214 · -10% | 244 · -6% | 33 · -25% |
| H6 | 71 · -2% | 114 · -5% | 169 · -7% | 240 · -7% | 275 · -8% | 34 · -32% |
| D | 67 · +2% | 114 · -3% | 166 · -3% | 241 · -7% | 284 · -7% | 25 · -24%* |
| L | 62 · -11% | 106 · -1% | 164 · -8% | 217 · -5% | 261 · -8% | 45 · -33% |
| D+conf | 10 · +16%* | 21 · -9%* | 29 · -1%* | 47 · -6% | 58 · -4% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 65 · -7% | 86 · -16% | 91 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -25% | 92 · -11% | 137 · -13% | 203 · -11% | 240 · -13% | 37 · +8% |
| H6 | 62 · -27% | 108 · -11% | 159 · -13% | 240 · -7% | 271 · -5% | 38 · -6% |
| D | 62 · -27% | 113 · -18% | 162 · -11% | 238 · -6% | 275 · -5% | 34 · -25% |
| L | 74 · -30% | 111 · -21% | 160 · -8% | 232 · -3% | 268 · -3% | 37 · -8% |
| D+conf | 6 · +31%* | 22 · +45%* | 33 · +44% | 51 · +27% | 62 · +24% | 8 · -67%* |
| D+fade | 42 · -34% | 60 · -28% | 77 · -34% | 103 · -33% | 105 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 56 · -10% | 93 · -16% | 146 · -13% | 214 · -13% | 242 · -14% | 35 · -27% |
| H6 | 70 · -19% | 123 · -14% | 180 · -10% | 250 · -11% | 277 · -9% | 32 · -11% |
| D | 67 · -1% | 111 · -8% | 174 · -3% | 248 · -7% | 276 · -8% | 33 · -4% |
| L | 68 · +3% | 103 · -11% | 161 · -9% | 230 · -9% | 269 · -12% | 36 · +24% |
| D+conf | 8 · +62%* | 14 · +14%* | 29 · -14%* | 47 · -8% | 51 · -2% | 17 · -1%* |
| D+fade | 38 · -26% | 58 · -16% | 82 · -16% | 104 · -19% | 108 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 71 · -17% | 99 · -11% | 148 · -6% | 211 · -3% | 66 · -28% |
| H6 | 26 · -34%* | 79 · -30% | 128 · -20% | 172 · -9% | 235 · -12% | 74 · +1% |
| D | 27 · -43%* | 82 · -21% | 130 · -10% | 182 · -15% | 241 · -9% | 68 · -5% |
| L | 29 · -54%* | 85 · -17% | 130 · -9% | 187 · -14% | 242 · -9% | 64 · -23% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 51 · +24% | 26 · +17%* |
| D+fade | 18 · -47%* | 46 · -33% | 66 · -19% | 84 · -27% | 95 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 131. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.147 (n=143) | +0.012 (n=170) | -0.024 (n=168) | -0.032 (n=157) | -0.125 (n=32) | -0.014 (n=70) |
| spread · B | +0.035 (n=142) | +0.006 (n=169) | -0.036 (n=166) | +0.049 (n=164) | -0.241 (n=29) | +0.000 (n=65) |
| ml · A | -0.001 (n=137) | -0.003 (n=159) | -0.002 (n=162) | -0.000 (n=160) | +0.000 (n=33) | -0.004 (n=77) |
| ml · B | -0.005 (n=146) | -0.002 (n=180) | -0.002 (n=174) | -0.000 (n=161) | -0.001 (n=29) | -0.001 (n=82) |
| total · T | +0.960 (n=99) | +0.297 (n=128) | +0.108 (n=130) | +0.008 (n=130) | -0.087 (n=23) | +0.258 (n=66) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 277 | -0.044 (-0.15) | – | – | – |
| spread · A · D | 309 | -0.033 (-0.13) | – | – | – |
| spread · B · E | 277 | -0.188 (-0.69) | – | – | – |
| spread · B · D | 309 | -0.114 (-0.44) | – | – | – |
| ml · A · E | 277 | – | 0.2237 | 0.2137 | +0.0101 (2.42) |
| ml · A · D | 309 | – | 0.2228 | 0.2130 | +0.0097 (2.22) |
| ml · B · E | 277 | – | 0.2237 | 0.2137 | +0.0100 (2.03) |
| ml · B · D | 309 | – | 0.2230 | 0.2130 | +0.0100 (2.16) |
| total · T · E | 277 | +0.061 (0.19) | – | – | – |
| total · T · D | 309 | -0.339 (-1.21) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._