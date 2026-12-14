# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **302** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -5% | 87 · -12% | 138 · -13% | 201 · -19% | 237 · -14% | 34 · -5% |
| H6 | 46 · -22% | 93 · -18% | 164 · -8% | 233 · -11% | 260 · -10% | 42 · -5% |
| D | 54 · -19% | 103 · -15% | 163 · -7% | 221 · -8% | 268 · -7% | 34 · +1% |
| L | 60 · -34% | 109 · -16% | 152 · -5% | 221 · -3% | 256 · -4% | 43 · -20% |
| D+conf | 7 · +8%* | 17 · +24%* | 30 · +35% | 44 · +26% | 58 · +13% | 12 · -4%* |
| D+fade | 32 · -29% | 50 · -20% | 69 · -10% | 82 · -10% | 83 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -22% | 89 · -12% | 139 · -7% | 209 · -12% | 239 · -8% | 32 · -29% |
| H6 | 68 · -5% | 109 · -10% | 163 · -10% | 234 · -10% | 268 · -10% | 34 · -32% |
| D | 63 · -3% | 109 · -8% | 160 · -6% | 234 · -10% | 277 · -10% | 25 · -24%* |
| L | 58 · -18% | 101 · -6% | 157 · -12% | 210 · -9% | 254 · -11% | 45 · -33% |
| D+conf | 8 · -4%* | 19 · -20%* | 27 · -8%* | 45 · -11% | 56 · -8% | 5 · +14%* |
| D+fade | 27 · -2%* | 42 · -5% | 64 · -8% | 85 · -18% | 90 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -29% | 88 · -13% | 132 · -15% | 198 · -12% | 235 · -14% | 36 · +11% |
| H6 | 58 · -31% | 104 · -13% | 154 · -15% | 234 · -7% | 265 · -5% | 37 · -4% |
| D | 58 · -31% | 109 · -20% | 158 · -12% | 231 · -6% | 268 · -5% | 34 · -25% |
| L | 70 · -34% | 107 · -23% | 156 · -9% | 225 · -3% | 261 · -3% | 37 · -8% |
| D+conf | 4 · -5%* | 20 · +40%* | 31 · +40% | 48 · +24% | 59 · +21% | 8 · -67%* |
| D+fade | 40 · -34% | 58 · -28% | 75 · -34% | 100 · -32% | 102 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -14% | 90 · -19% | 143 · -15% | 209 · -14% | 236 · -14% | 35 · -27% |
| H6 | 68 · -21% | 118 · -15% | 174 · -12% | 243 · -13% | 270 · -10% | 32 · -11% |
| D | 63 · -5% | 106 · -10% | 168 · -6% | 242 · -9% | 270 · -10% | 32 · -7% |
| L | 65 · -0% | 98 · -13% | 155 · -12% | 223 · -12% | 262 · -15% | 36 · +24% |
| D+conf | 5 · +52%* | 11 · -4%* | 26 · -25%* | 44 · -14% | 48 · -8% | 17 · -1%* |
| D+fade | 37 · -28% | 56 · -15% | 80 · -15% | 102 · -19% | 106 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 69 · -17% | 96 · -11% | 145 · -5% | 208 · -3% | 63 · -30% |
| H6 | 26 · -34%* | 78 · -29% | 123 · -21% | 167 · -10% | 230 · -13% | 72 · +1% |
| D | 27 · -43%* | 81 · -20% | 126 · -12% | 177 · -16% | 234 · -10% | 68 · -5% |
| L | 29 · -54%* | 84 · -16% | 127 · -10% | 182 · -15% | 235 · -10% | 64 · -23% |
| D+conf | 3 · +28%* | 11 · +21%* | 22 · +13%* | 36 · +17% | 49 · +25% | 26 · +17%* |
| D+fade | 18 · -47%* | 46 · -33% | 65 · -21% | 83 · -29% | 93 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 131. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.174 (n=138) | +0.018 (n=164) | +0.000 (n=163) | -0.026 (n=152) | -0.033 (n=30) | +0.000 (n=69) |
| spread · B | +0.029 (n=139) | +0.012 (n=163) | -0.019 (n=160) | +0.051 (n=157) | -0.148 (n=27) | +0.016 (n=64) |
| ml · A | -0.001 (n=132) | -0.003 (n=154) | -0.001 (n=158) | -0.000 (n=156) | +0.000 (n=31) | -0.004 (n=75) |
| ml · B | -0.006 (n=143) | -0.001 (n=174) | -0.002 (n=168) | -0.000 (n=155) | -0.002 (n=26) | -0.001 (n=80) |
| total · T | +0.958 (n=96) | +0.301 (n=123) | +0.111 (n=126) | +0.016 (n=127) | -0.136 (n=22) | +0.246 (n=65) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 271 | -0.207 (-0.67) | – | – | – |
| spread · A · D | 302 | -0.156 (-0.59) | – | – | – |
| spread · B · E | 271 | -0.278 (-1.02) | – | – | – |
| spread · B · D | 302 | -0.237 (-0.91) | – | – | – |
| ml · A · E | 271 | – | 0.2257 | 0.2144 | +0.0113 (2.73) |
| ml · A · D | 302 | – | 0.2233 | 0.2127 | +0.0105 (2.40) |
| ml · B · E | 271 | – | 0.2258 | 0.2144 | +0.0114 (2.29) |
| ml · B · D | 302 | – | 0.2242 | 0.2127 | +0.0115 (2.48) |
| total · T · E | 271 | +0.079 (0.25) | – | – | – |
| total · T · D | 302 | -0.335 (-1.19) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._