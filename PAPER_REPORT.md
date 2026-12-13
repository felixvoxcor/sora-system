# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **295** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -5% | 85 · -12% | 135 · -12% | 196 · -18% | 232 · -13% | 34 · -5% |
| H6 | 44 · -18% | 90 · -18% | 160 · -7% | 227 · -9% | 254 · -8% | 41 · -7% |
| D | 52 · -16% | 100 · -15% | 159 · -5% | 216 · -6% | 262 · -5% | 33 · -2% |
| L | 60 · -34% | 106 · -16% | 149 · -4% | 215 · -2% | 250 · -3% | 42 · -22% |
| D+conf | 7 · +8%* | 16 · +19%* | 29 · +33%* | 43 · +25% | 57 · +11% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 67 · -7% | 80 · -8% | 81 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · -24% | 88 · -13% | 138 · -7% | 206 · -12% | 236 · -8% | 30 · -24% |
| H6 | 67 · -4% | 108 · -9% | 161 · -9% | 229 · -9% | 263 · -9% | 32 · -28% |
| D | 63 · -3% | 108 · -7% | 159 · -6% | 231 · -8% | 273 · -9% | 22 · -22%* |
| L | 58 · -18% | 100 · -7% | 154 · -11% | 205 · -7% | 249 · -10% | 43 · -30% |
| D+conf | 8 · -4%* | 19 · -20%* | 27 · -8%* | 45 · -11% | 56 · -8% | 4 · -6%* |
| D+fade | 27 · -2%* | 42 · -5% | 64 · -8% | 83 · -16% | 88 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -31% | 86 · -18% | 128 · -17% | 193 · -13% | 230 · -15% | 36 · +11% |
| H6 | 57 · -32% | 101 · -16% | 149 · -16% | 229 · -8% | 258 · -5% | 37 · -4% |
| D | 56 · -31% | 106 · -23% | 153 · -13% | 225 · -6% | 262 · -5% | 33 · -27% |
| L | 70 · -34% | 107 · -23% | 151 · -10% | 220 · -3% | 255 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 47 · +17% | 58 · +16% | 8 · -67%* |
| D+fade | 39 · -32% | 57 · -27% | 72 · -31% | 97 · -30% | 99 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -14% | 90 · -19% | 142 · -16% | 206 · -14% | 232 · -14% | 34 · -25% |
| H6 | 68 · -21% | 118 · -15% | 171 · -12% | 238 · -13% | 264 · -9% | 31 · -12% |
| D | 63 · -5% | 105 · -9% | 167 · -5% | 237 · -8% | 263 · -9% | 32 · -7% |
| L | 65 · -0% | 98 · -13% | 152 · -12% | 218 · -11% | 255 · -13% | 36 · +24% |
| D+conf | 5 · +52%* | 11 · -4%* | 26 · -25%* | 43 · -16% | 47 · -9% | 17 · -1%* |
| D+fade | 37 · -28% | 56 · -15% | 80 · -15% | 100 · -17% | 103 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 67 · -15% | 94 · -9% | 142 · -5% | 205 · -2% | 61 · -31% |
| H6 | 25 · -31%* | 77 · -28% | 121 · -20% | 165 · -9% | 226 · -11% | 69 · -3% |
| D | 26 · -41%* | 80 · -19% | 125 · -11% | 175 · -15% | 230 · -9% | 65 · -3% |
| L | 28 · -52%* | 83 · -15% | 126 · -9% | 180 · -14% | 232 · -9% | 60 · -21% |
| D+conf | 3 · +28%* | 11 · +21%* | 22 · +13%* | 35 · +20% | 48 · +27% | 25 · +14%* |
| D+fade | 17 · -44%* | 45 · -32% | 64 · -19% | 82 · -28% | 91 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.163 (n=135) | -0.006 (n=160) | -0.038 (n=159) | -0.027 (n=149) | -0.034 (n=29) | -0.104 (n=67) |
| spread · B | +0.029 (n=138) | +0.006 (n=161) | -0.025 (n=159) | +0.052 (n=154) | -0.148 (n=27) | +0.016 (n=64) |
| ml · A | -0.002 (n=128) | -0.003 (n=149) | -0.002 (n=153) | -0.000 (n=151) | +0.000 (n=30) | -0.005 (n=72) |
| ml · B | -0.006 (n=142) | -0.001 (n=171) | -0.002 (n=167) | -0.000 (n=152) | -0.002 (n=26) | -0.001 (n=80) |
| total · T | +0.957 (n=94) | +0.289 (n=121) | +0.096 (n=125) | +0.008 (n=126) | -0.136 (n=22) | +0.219 (n=64) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 266 | -0.211 (-0.67) | – | – | – |
| spread · A · D | 295 | -0.136 (-0.50) | – | – | – |
| spread · B · E | 266 | -0.289 (-1.05) | – | – | – |
| spread · B · D | 295 | -0.221 (-0.83) | – | – | – |
| ml · A · E | 266 | – | 0.2247 | 0.2131 | +0.0116 (2.79) |
| ml · A · D | 295 | – | 0.2230 | 0.2126 | +0.0104 (2.34) |
| ml · B · E | 266 | – | 0.2247 | 0.2131 | +0.0116 (2.31) |
| ml · B · D | 295 | – | 0.2240 | 0.2126 | +0.0113 (2.39) |
| total · T · E | 266 | +0.096 (0.29) | – | – | – |
| total · T · D | 295 | -0.315 (-1.10) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._