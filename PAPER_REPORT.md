# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **274** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -2% | 77 · -6% | 123 · -10% | 180 · -19% | 212 · -14% | 33 · -8% |
| H6 | 42 · -14% | 82 · -14% | 144 · -6% | 210 · -9% | 234 · -9% | 40 · -5% |
| D | 50 · -13% | 91 · -12% | 143 · -5% | 199 · -6% | 242 · -5% | 32 · +1% |
| L | 56 · -29% | 96 · -15% | 135 · -3% | 196 · -1% | 230 · -3% | 41 · -25% |
| D+conf | 6 · +26%* | 14 · +23%* | 26 · +41%* | 39 · +33% | 52 · +15% | 12 · -4%* |
| D+fade | 30 · -24% | 46 · -22% | 62 · -14% | 75 · -14% | 76 · -15% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -21% | 81 · -10% | 125 · -4% | 188 · -11% | 216 · -7% | 29 · -28%* |
| H6 | 61 · -1% | 100 · -5% | 149 · -7% | 214 · -8% | 245 · -8% | 29 · -40%* |
| D | 56 · +2% | 98 · -3% | 147 · -3% | 215 · -8% | 255 · -7% | 19 · -40%* |
| L | 51 · -11% | 90 · -3% | 139 · -10% | 188 · -6% | 230 · -9% | 41 · -26% |
| D+conf | 7 · +9%* | 16 · -5%* | 24 · +3%* | 41 · -2% | 52 · -1% | 2 · -100%* |
| D+fade | 25 · -1%* | 39 · -8% | 61 · -10% | 79 · -19% | 84 · -21% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -29% | 78 · -15% | 117 · -15% | 177 · -15% | 212 · -17% | 33 · +15% |
| H6 | 53 · -32% | 95 · -15% | 137 · -17% | 214 · -8% | 238 · -6% | 36 · -6% |
| D | 52 · -31% | 99 · -22% | 142 · -14% | 206 · -7% | 242 · -6% | 32 · -30% |
| L | 65 · -32% | 99 · -21% | 138 · -12% | 201 · -4% | 234 · -6% | 36 · -10% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 37 · -35% | 55 · -29% | 68 · -37% | 90 · -34% | 92 · -34% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · -13% | 82 · -16% | 130 · -14% | 190 · -16% | 214 · -16% | 31 · -25% |
| H6 | 62 · -20% | 109 · -16% | 160 · -11% | 223 · -14% | 248 · -11% | 26 · -24%* |
| D | 56 · -1% | 96 · -9% | 154 · -5% | 223 · -9% | 245 · -10% | 29 · -19%* |
| L | 57 · +7% | 89 · -14% | 139 · -12% | 201 · -13% | 237 · -15% | 33 · +29% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 37 · -28% | 54 · -20% | 78 · -19% | 97 · -21% | 100 · -23% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 90 · -11% | 136 · -5% | 192 · +1% | 53 · -28% |
| H6 | 22 · -31%* | 71 · -30% | 113 · -19% | 155 · -8% | 213 · -10% | 61 · -3% |
| D | 23 · -42%* | 75 · -18% | 118 · -12% | 164 · -14% | 216 · -7% | 58 · +2% |
| L | 25 · -54%* | 78 · -17% | 118 · -10% | 169 · -13% | 215 · -7% | 56 · -18% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 23 · +24%* |
| D+fade | 15 · -37%* | 42 · -27% | 61 · -15% | 76 · -22% | 84 · -16% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 129. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.163 (n=123) | +0.000 (n=144) | -0.042 (n=143) | -0.037 (n=135) | -0.038 (n=26) | -0.129 (n=62) |
| spread · B | +0.000 (n=125) | +0.007 (n=149) | -0.034 (n=147) | +0.043 (n=139) | -0.167 (n=24) | +0.000 (n=61) |
| ml · A | -0.002 (n=117) | -0.004 (n=137) | -0.003 (n=142) | -0.000 (n=138) | -0.000 (n=28) | -0.005 (n=68) |
| ml · B | -0.006 (n=130) | -0.002 (n=160) | -0.003 (n=154) | -0.001 (n=139) | -0.005 (n=22) | -0.001 (n=78) |
| total · T | +1.044 (n=90) | +0.336 (n=113) | +0.136 (n=118) | +0.034 (n=118) | -0.143 (n=21) | +0.246 (n=61) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 245 | -0.269 (-0.84) | – | – | – |
| spread · A · D | 274 | -0.172 (-0.63) | – | – | – |
| spread · B · E | 245 | -0.331 (-1.18) | – | – | – |
| spread · B · D | 274 | -0.267 (-0.99) | – | – | – |
| ml · A · E | 245 | – | 0.2203 | 0.2087 | +0.0116 (2.71) |
| ml · A · D | 274 | – | 0.2190 | 0.2084 | +0.0106 (2.30) |
| ml · B · E | 245 | – | 0.2191 | 0.2087 | +0.0104 (2.05) |
| ml · B · D | 274 | – | 0.2185 | 0.2084 | +0.0101 (2.13) |
| total · T · E | 245 | +0.234 (0.70) | – | – | – |
| total · T · D | 274 | -0.233 (-0.78) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._