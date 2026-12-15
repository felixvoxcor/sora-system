# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **306** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -3% | 89 · -10% | 140 · -11% | 203 · -18% | 239 · -13% | 35 · -2% |
| H6 | 48 · -17% | 95 · -16% | 167 · -8% | 236 · -10% | 263 · -9% | 43 · -3% |
| D | 56 · -15% | 105 · -13% | 165 · -5% | 224 · -7% | 271 · -6% | 35 · +3% |
| L | 62 · -30% | 111 · -14% | 154 · -4% | 224 · -2% | 259 · -4% | 44 · -18% |
| D+conf | 7 · +8%* | 17 · +24%* | 30 · +35% | 44 · +26% | 58 · +13% | 12 · -4%* |
| D+fade | 33 · -25% | 51 · -18% | 70 · -8% | 83 · -9% | 84 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -20% | 90 · -11% | 140 · -6% | 211 · -11% | 241 · -7% | 33 · -25% |
| H6 | 70 · -3% | 111 · -8% | 166 · -9% | 237 · -8% | 272 · -9% | 34 · -32% |
| D | 65 · -1% | 111 · -6% | 163 · -4% | 238 · -8% | 281 · -9% | 25 · -24%* |
| L | 60 · -15% | 103 · -4% | 161 · -9% | 214 · -7% | 258 · -9% | 45 · -33% |
| D+conf | 8 · -4%* | 19 · -20%* | 27 · -8%* | 45 · -11% | 56 · -8% | 5 · +14%* |
| D+fade | 28 · +2%* | 43 · -3% | 65 · -7% | 86 · -16% | 91 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -26% | 90 · -11% | 134 · -14% | 200 · -11% | 237 · -14% | 37 · +8% |
| H6 | 60 · -28% | 106 · -11% | 156 · -14% | 237 · -7% | 268 · -5% | 38 · -6% |
| D | 60 · -28% | 111 · -18% | 160 · -11% | 235 · -6% | 272 · -5% | 34 · -25% |
| L | 72 · -31% | 109 · -21% | 158 · -8% | 229 · -3% | 265 · -4% | 37 · -8% |
| D+conf | 5 · +19%* | 21 · +43%* | 32 · +42% | 49 · +25% | 60 · +23% | 8 · -67%* |
| D+fade | 41 · -32% | 59 · -27% | 76 · -33% | 102 · -32% | 104 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -12% | 91 · -18% | 144 · -14% | 211 · -13% | 239 · -14% | 35 · -27% |
| H6 | 69 · -20% | 120 · -14% | 177 · -10% | 247 · -12% | 274 · -9% | 32 · -11% |
| D | 65 · -3% | 108 · -9% | 171 · -3% | 245 · -7% | 273 · -8% | 33 · -4% |
| L | 67 · +2% | 100 · -12% | 158 · -9% | 227 · -9% | 266 · -12% | 36 · +24% |
| D+conf | 6 · +62%* | 12 · +6%* | 27 · -20%* | 45 · -11% | 49 · -5% | 17 · -1%* |
| D+fade | 38 · -26% | 57 · -15% | 81 · -14% | 103 · -18% | 107 · -21% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 70 · -16% | 98 · -10% | 147 · -5% | 210 · -3% | 64 · -28% |
| H6 | 26 · -34%* | 78 · -29% | 126 · -20% | 170 · -9% | 233 · -12% | 73 · -1% |
| D | 27 · -43%* | 81 · -20% | 128 · -10% | 180 · -15% | 238 · -9% | 68 · -5% |
| L | 29 · -54%* | 84 · -16% | 129 · -8% | 185 · -14% | 239 · -9% | 64 · -23% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 51 · +24% | 26 · +17%* |
| D+fade | 18 · -47%* | 46 · -33% | 65 · -21% | 83 · -29% | 94 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 131. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.143 (n=140) | +0.012 (n=167) | -0.006 (n=165) | -0.032 (n=154) | -0.033 (n=30) | -0.014 (n=70) |
| spread · B | +0.029 (n=140) | +0.006 (n=166) | -0.018 (n=163) | +0.050 (n=161) | -0.148 (n=27) | +0.000 (n=65) |
| ml · A | -0.001 (n=134) | -0.003 (n=156) | -0.001 (n=160) | -0.000 (n=158) | +0.001 (n=32) | -0.004 (n=76) |
| ml · B | -0.005 (n=144) | -0.002 (n=177) | -0.002 (n=171) | -0.000 (n=158) | -0.001 (n=27) | -0.001 (n=81) |
| total · T | +0.969 (n=98) | +0.294 (n=126) | +0.102 (n=128) | +0.008 (n=129) | -0.087 (n=23) | +0.246 (n=65) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 274 | -0.088 (-0.28) | – | – | – |
| spread · A · D | 306 | -0.047 (-0.18) | – | – | – |
| spread · B · E | 274 | -0.225 (-0.81) | – | – | – |
| spread · B · D | 306 | -0.138 (-0.52) | – | – | – |
| ml · A · E | 274 | – | 0.2249 | 0.2144 | +0.0105 (2.53) |
| ml · A · D | 306 | – | 0.2238 | 0.2138 | +0.0100 (2.28) |
| ml · B · E | 274 | – | 0.2252 | 0.2144 | +0.0108 (2.18) |
| ml · B · D | 306 | – | 0.2244 | 0.2138 | +0.0105 (2.28) |
| total · T · E | 274 | +0.122 (0.38) | – | – | – |
| total · T · D | 306 | -0.304 (-1.09) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._