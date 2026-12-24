# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **377** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 55 · -3% | 113 · -4% | 172 · -6% | 253 · -12% | 293 · -8% | 41 · -2% |
| H6 | 64 · -14% | 122 · -10% | 206 · -4% | 294 · -7% | 328 · -7% | 49 · -3% |
| D | 74 · -7% | 130 · -11% | 209 · -4% | 283 · -5% | 338 · -6% | 39 · -2% |
| L | 83 · -22% | 144 · -11% | 199 · +0% | 284 · -1% | 324 · -3% | 50 · -24% |
| D+conf | 8 · +19%* | 19 · +21%* | 40 · +30% | 55 · +22% | 72 · +10% | 13 · +4%* |
| D+fade | 41 · -21% | 59 · -16% | 82 · -10% | 97 · -10% | 98 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 75 · -9% | 117 · -4% | 176 · -0% | 252 · -7% | 291 · -3% | 43 · -24% |
| H6 | 96 · +0% | 144 · -3% | 214 · -4% | 294 · -7% | 335 · -8% | 42 · -17% |
| D | 91 · +3% | 144 · -1% | 208 · -3% | 299 · -6% | 348 · -7% | 29 · -21%* |
| L | 85 · -8% | 137 · -0% | 210 · -7% | 267 · -5% | 319 · -6% | 55 · -24% |
| D+conf | 11 · +5%* | 24 · -12%* | 32 · -4% | 55 · -2% | 66 · -1% | 5 · +14%* |
| D+fade | 37 · +3% | 53 · +0% | 81 · -9% | 105 · -15% | 112 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 58 · -22% | 112 · -15% | 172 · -13% | 247 · -7% | 288 · -11% | 45 · +2% |
| H6 | 74 · -25% | 134 · -8% | 196 · -10% | 290 · -9% | 333 · -7% | 44 · -1% |
| D | 75 · -16% | 137 · -12% | 204 · -10% | 292 · -8% | 339 · -7% | 38 · -17% |
| L | 90 · -22% | 141 · -15% | 204 · -6% | 289 · -6% | 330 · -6% | 43 · -4% |
| D+conf | 6 · +31%* | 25 · +36%* | 42 · +27% | 64 · +12% | 76 · +18% | 11 · -44%* |
| D+fade | 49 · -24% | 70 · -17% | 92 · -24% | 120 · -27% | 124 · -26% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 74 · -8% | 114 · -12% | 176 · -7% | 254 · -8% | 288 · -10% | 45 · -3% |
| H6 | 94 · -14% | 153 · -11% | 220 · -7% | 301 · -7% | 339 · -7% | 38 · -21% |
| D | 90 · -3% | 141 · -2% | 214 · -1% | 304 · -6% | 338 · -8% | 39 · +3% |
| L | 90 · -1% | 132 · -11% | 203 · -7% | 280 · -7% | 325 · -9% | 48 · +10% |
| D+conf | 13 · +9%* | 20 · -1%* | 38 · -16% | 61 · -1% | 65 · +3% | 17 · -1%* |
| D+fade | 47 · -11% | 70 · -2% | 98 · -5% | 124 · -10% | 128 · -13% | 3 · +81%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 23 · -17%* | 74 · -18% | 107 · -11% | 167 · -6% | 247 · -2% | 87 · -23% |
| H6 | 26 · -34%* | 89 · -27% | 143 · -19% | 200 · -11% | 285 · -14% | 92 · +6% |
| D | 29 · -41%* | 96 · -20% | 150 · -12% | 215 · -17% | 292 · -10% | 85 · -10% |
| L | 32 · -58% | 98 · -18% | 151 · -10% | 218 · -14% | 297 · -11% | 77 · -18% |
| D+conf | 3 · +28%* | 11 · +21%* | 23 · +16%* | 38 · +16% | 54 · +24% | 27 · +13%* |
| D+fade | 20 · -43%* | 57 · -26% | 82 · -16% | 107 · -25% | 121 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 135. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.093 (n=172) | +0.024 (n=206) | +0.019 (n=209) | -0.005 (n=199) | -0.175 (n=40) | +0.012 (n=82) |
| spread · B | +0.080 (n=176) | +0.117 (n=214) | +0.029 (n=208) | +0.090 (n=210) | -0.375 (n=32) | +0.037 (n=81) |
| ml · A | -0.002 (n=172) | -0.003 (n=196) | -0.001 (n=204) | -0.000 (n=204) | -0.002 (n=42) | -0.003 (n=92) |
| ml · B | -0.005 (n=176) | -0.000 (n=220) | -0.001 (n=214) | +0.000 (n=203) | -0.005 (n=38) | -0.001 (n=98) |
| total · T | +0.935 (n=107) | +0.238 (n=143) | +0.087 (n=150) | +0.020 (n=151) | -0.087 (n=23) | +0.195 (n=82) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 334 | +0.015 (0.06) | – | – | – |
| spread · A · D | 377 | +0.021 (0.09) | – | – | – |
| spread · B · E | 334 | +0.036 (0.15) | – | – | – |
| spread · B · D | 377 | +0.008 (0.04) | – | – | – |
| ml · A · E | 333 | – | 0.2238 | 0.2140 | +0.0098 (2.54) |
| ml · A · D | 377 | – | 0.2242 | 0.2142 | +0.0100 (2.41) |
| ml · B · E | 333 | – | 0.2219 | 0.2140 | +0.0079 (1.75) |
| ml · B · D | 377 | – | 0.2228 | 0.2142 | +0.0086 (2.03) |
| total · T · E | 334 | +0.056 (0.18) | – | – | – |
| total · T · D | 377 | -0.440 (-1.71) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._