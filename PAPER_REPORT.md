# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **298** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -5% | 85 · -12% | 135 · -12% | 197 · -19% | 233 · -13% | 34 · -5% |
| H6 | 44 · -18% | 90 · -18% | 160 · -7% | 229 · -10% | 256 · -9% | 42 · -5% |
| D | 52 · -16% | 100 · -15% | 159 · -5% | 217 · -7% | 264 · -6% | 34 · +1% |
| L | 60 · -34% | 106 · -16% | 149 · -4% | 217 · -2% | 252 · -3% | 43 · -20% |
| D+conf | 7 · +8%* | 16 · +19%* | 29 · +33%* | 43 · +25% | 57 · +11% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 67 · -7% | 80 · -8% | 81 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · -24% | 88 · -13% | 138 · -7% | 207 · -12% | 237 · -8% | 30 · -24% |
| H6 | 68 · -5% | 109 · -10% | 162 · -10% | 231 · -9% | 265 · -9% | 33 · -30% |
| D | 63 · -3% | 109 · -8% | 160 · -6% | 232 · -9% | 274 · -9% | 24 · -28%* |
| L | 58 · -18% | 100 · -7% | 156 · -12% | 207 · -8% | 251 · -10% | 44 · -31% |
| D+conf | 8 · -4%* | 19 · -20%* | 27 · -8%* | 45 · -11% | 56 · -8% | 4 · -6%* |
| D+fade | 27 · -2%* | 42 · -5% | 64 · -8% | 83 · -16% | 88 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -31% | 86 · -18% | 128 · -17% | 194 · -13% | 231 · -16% | 36 · +11% |
| H6 | 57 · -32% | 101 · -16% | 150 · -16% | 230 · -8% | 261 · -6% | 37 · -4% |
| D | 56 · -31% | 106 · -23% | 154 · -13% | 227 · -7% | 264 · -5% | 34 · -25% |
| L | 70 · -34% | 107 · -23% | 152 · -10% | 221 · -3% | 257 · -4% | 37 · -8% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 47 · +17% | 58 · +16% | 8 · -67%* |
| D+fade | 39 · -32% | 57 · -27% | 73 · -32% | 98 · -31% | 100 · -31% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -14% | 90 · -19% | 142 · -16% | 207 · -15% | 233 · -15% | 34 · -25% |
| H6 | 68 · -21% | 118 · -15% | 173 · -12% | 241 · -13% | 267 · -10% | 31 · -12% |
| D | 63 · -5% | 106 · -10% | 168 · -6% | 239 · -9% | 266 · -10% | 32 · -7% |
| L | 65 · -0% | 98 · -13% | 154 · -13% | 221 · -12% | 258 · -14% | 36 · +24% |
| D+conf | 5 · +52%* | 11 · -4%* | 26 · -25%* | 43 · -16% | 47 · -9% | 17 · -1%* |
| D+fade | 37 · -28% | 56 · -15% | 80 · -15% | 101 · -18% | 104 · -20% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 68 · -16% | 95 · -10% | 143 · -5% | 206 · -3% | 61 · -31% |
| H6 | 26 · -34%* | 78 · -29% | 122 · -20% | 166 · -9% | 228 · -12% | 70 · -2% |
| D | 27 · -43%* | 81 · -20% | 126 · -12% | 176 · -15% | 232 · -9% | 66 · -5% |
| L | 29 · -54%* | 84 · -16% | 127 · -10% | 181 · -15% | 234 · -9% | 61 · -22% |
| D+conf | 3 · +28%* | 11 · +21%* | 22 · +13%* | 35 · +20% | 48 · +27% | 25 · +14%* |
| D+fade | 18 · -47%* | 46 · -33% | 65 · -21% | 83 · -29% | 92 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.163 (n=135) | -0.006 (n=160) | -0.038 (n=159) | -0.027 (n=149) | -0.034 (n=29) | -0.104 (n=67) |
| spread · B | +0.029 (n=138) | +0.019 (n=162) | -0.019 (n=160) | +0.051 (n=156) | -0.148 (n=27) | +0.016 (n=64) |
| ml · A | -0.002 (n=128) | -0.003 (n=150) | -0.002 (n=154) | -0.000 (n=152) | +0.000 (n=30) | -0.005 (n=73) |
| ml · B | -0.006 (n=142) | -0.001 (n=173) | -0.002 (n=168) | -0.000 (n=154) | -0.002 (n=26) | -0.001 (n=80) |
| total · T | +0.937 (n=95) | +0.295 (n=122) | +0.111 (n=126) | +0.016 (n=127) | -0.136 (n=22) | +0.246 (n=65) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 267 | -0.214 (-0.68) | – | – | – |
| spread · A · D | 298 | -0.137 (-0.51) | – | – | – |
| spread · B · E | 267 | -0.292 (-1.06) | – | – | – |
| spread · B · D | 298 | -0.219 (-0.83) | – | – | – |
| ml · A · E | 267 | – | 0.2251 | 0.2134 | +0.0117 (2.84) |
| ml · A · D | 298 | – | 0.2227 | 0.2121 | +0.0106 (2.41) |
| ml · B · E | 267 | – | 0.2252 | 0.2134 | +0.0118 (2.35) |
| ml · B · D | 298 | – | 0.2237 | 0.2121 | +0.0116 (2.47) |
| total · T · E | 267 | +0.078 (0.24) | – | – | – |
| total · T · D | 298 | -0.328 (-1.16) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._