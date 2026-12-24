# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **381** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 56 · -2% | 114 · -3% | 174 · -5% | 257 · -11% | 297 · -8% | 41 · -2% |
| H6 | 64 · -14% | 122 · -10% | 208 · -3% | 298 · -6% | 332 · -6% | 49 · -3% |
| D | 74 · -7% | 131 · -10% | 211 · -3% | 287 · -5% | 342 · -5% | 39 · -2% |
| L | 83 · -22% | 145 · -11% | 201 · +1% | 288 · -1% | 328 · -2% | 50 · -24% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 56 · +24% | 73 · +11% | 13 · +4%* |
| D+fade | 41 · -21% | 60 · -15% | 84 · -8% | 99 · -8% | 100 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 75 · -9% | 117 · -4% | 178 · -0% | 256 · -7% | 295 · -3% | 43 · -24% |
| H6 | 96 · +0% | 146 · -3% | 216 · -4% | 296 · -7% | 339 · -8% | 42 · -17% |
| D | 92 · +4% | 146 · -1% | 211 · -3% | 303 · -6% | 352 · -7% | 29 · -21%* |
| L | 86 · -7% | 140 · +0% | 214 · -7% | 271 · -5% | 323 · -6% | 55 · -24% |
| D+conf | 11 · +5%* | 24 · -12%* | 33 · -7% | 56 · -4% | 67 · -3% | 5 · +14%* |
| D+fade | 38 · +5% | 55 · -0% | 83 · -9% | 107 · -15% | 114 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 59 · -20% | 114 · -14% | 176 · -14% | 251 · -8% | 292 · -11% | 45 · +2% |
| H6 | 74 · -25% | 134 · -8% | 200 · -11% | 294 · -9% | 337 · -7% | 44 · -1% |
| D | 75 · -16% | 139 · -14% | 206 · -11% | 296 · -8% | 343 · -8% | 38 · -17% |
| L | 90 · -22% | 143 · -16% | 206 · -7% | 293 · -6% | 334 · -6% | 43 · -4% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 65 · +13% | 77 · +18% | 11 · -44%* |
| D+fade | 49 · -24% | 71 · -18% | 93 · -25% | 121 · -27% | 125 · -27% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 75 · -9% | 116 · -14% | 178 · -8% | 257 · -8% | 292 · -10% | 45 · -3% |
| H6 | 94 · -14% | 154 · -12% | 222 · -8% | 303 · -8% | 341 · -8% | 40 · -19% |
| D | 91 · -4% | 143 · -4% | 216 · -2% | 307 · -6% | 342 · -8% | 39 · +3% |
| L | 91 · -1% | 135 · -11% | 206 · -8% | 284 · -8% | 329 · -10% | 48 · +10% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 62 · -1% | 66 · +3% | 17 · -1%* |
| D+fade | 47 · -11% | 71 · -3% | 99 · -6% | 125 · -11% | 129 · -14% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 108 · -12% | 168 · -7% | 250 · -2% | 88 · -22% |
| H6 | 26 · -34%* | 89 · -27% | 144 · -19% | 201 · -12% | 288 · -14% | 93 · +5% |
| D | 29 · -41%* | 96 · -20% | 151 · -13% | 217 · -18% | 294 · -11% | 87 · -12% |
| L | 32 · -58% | 98 · -18% | 153 · -12% | 220 · -15% | 299 · -12% | 79 · -18% |
| D+conf | 3 · +28%* | 11 · +21%* | 24 · +12%* | 39 · +13% | 55 · +22% | 27 · +13%* |
| D+fade | 20 · -43%* | 57 · -26% | 82 · -16% | 107 · -25% | 121 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.109 (n=174) | +0.019 (n=208) | +0.019 (n=211) | -0.005 (n=201) | -0.175 (n=40) | +0.012 (n=84) |
| spread · B | +0.051 (n=178) | +0.111 (n=216) | +0.028 (n=211) | +0.084 (n=214) | -0.364 (n=33) | +0.036 (n=83) |
| ml · A | -0.002 (n=176) | -0.003 (n=200) | -0.001 (n=206) | -0.000 (n=206) | -0.002 (n=42) | -0.003 (n=93) |
| ml · B | -0.005 (n=178) | -0.001 (n=222) | -0.001 (n=216) | +0.000 (n=206) | -0.005 (n=38) | -0.001 (n=99) |
| total · T | +0.935 (n=108) | +0.236 (n=144) | +0.086 (n=151) | +0.026 (n=153) | -0.083 (n=24) | +0.195 (n=82) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 338 | +0.017 (0.06) | – | – | – |
| spread · A · D | 381 | +0.012 (0.05) | – | – | – |
| spread · B · E | 338 | +0.041 (0.17) | – | – | – |
| spread · B · D | 381 | +0.004 (0.02) | – | – | – |
| ml · A · E | 337 | – | 0.2225 | 0.2128 | +0.0097 (2.53) |
| ml · A · D | 381 | – | 0.2230 | 0.2129 | +0.0101 (2.45) |
| ml · B · E | 337 | – | 0.2209 | 0.2128 | +0.0082 (1.83) |
| ml · B · D | 381 | – | 0.2218 | 0.2129 | +0.0089 (2.10) |
| total · T · E | 338 | +0.051 (0.17) | – | – | – |
| total · T · D | 381 | -0.465 (-1.81) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._