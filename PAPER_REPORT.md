# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **286** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -2% | 83 · -10% | 132 · -12% | 190 · -20% | 223 · -14% | 34 · -5% |
| H6 | 43 · -16% | 88 · -16% | 154 · -7% | 221 · -10% | 246 · -9% | 40 · -5% |
| D | 51 · -14% | 98 · -13% | 153 · -5% | 210 · -7% | 254 · -5% | 32 · +1% |
| L | 59 · -32% | 103 · -15% | 143 · -4% | 208 · -1% | 242 · -3% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 42 · +28% | 55 · +12% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 65 · -10% | 78 · -10% | 79 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 50 · -24% | 85 · -12% | 132 · -6% | 198 · -11% | 227 · -7% | 30 · -24% |
| H6 | 65 · -4% | 104 · -7% | 156 · -7% | 223 · -9% | 255 · -8% | 31 · -31% |
| D | 60 · -2% | 104 · -5% | 154 · -4% | 225 · -8% | 265 · -7% | 21 · -27%* |
| L | 54 · -16% | 96 · -5% | 148 · -10% | 198 · -6% | 241 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 43 · -6% | 54 · -4% | 3 · -36%* |
| D+fade | 25 · -1%* | 40 · -5% | 62 · -8% | 81 · -16% | 86 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 42 · -27% | 84 · -16% | 126 · -16% | 188 · -13% | 223 · -16% | 34 · +17% |
| H6 | 55 · -29% | 99 · -14% | 145 · -16% | 224 · -8% | 250 · -5% | 36 · -6% |
| D | 54 · -29% | 104 · -21% | 150 · -12% | 218 · -5% | 254 · -5% | 32 · -30% |
| L | 68 · -32% | 104 · -23% | 146 · -10% | 213 · -2% | 246 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 47 · +17% | 58 · +16% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 93 · -29% | 95 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · -16% | 87 · -19% | 136 · -14% | 199 · -13% | 224 · -14% | 33 · -30% |
| H6 | 66 · -22% | 114 · -14% | 166 · -10% | 233 · -12% | 258 · -9% | 28 · -13%* |
| D | 60 · -4% | 101 · -8% | 162 · -4% | 232 · -7% | 256 · -8% | 30 · -13% |
| L | 61 · +2% | 94 · -12% | 147 · -10% | 212 · -9% | 248 · -12% | 34 · +26% |
| D+conf | 4 · +89%* | 10 · +6%* | 25 · -22%* | 42 · -14% | 46 · -7% | 16 · -6%* |
| D+fade | 37 · -28% | 55 · -14% | 79 · -14% | 99 · -16% | 102 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 21 · -18%* | 66 · -16% | 93 · -10% | 139 · -4% | 197 · +1% | 60 · -33% |
| H6 | 23 · -34%* | 75 · -29% | 118 · -19% | 160 · -8% | 221 · -11% | 65 · -3% |
| D | 24 · -44%* | 78 · -19% | 122 · -12% | 170 · -15% | 224 · -8% | 62 · -5% |
| L | 26 · -56%* | 81 · -15% | 122 · -9% | 175 · -14% | 225 · -8% | 58 · -21% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 16 · -40%* | 44 · -30% | 63 · -18% | 80 · -26% | 89 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.167 (n=132) | +0.000 (n=154) | -0.033 (n=153) | -0.028 (n=143) | -0.036 (n=28) | -0.108 (n=65) |
| spread · B | +0.000 (n=132) | +0.000 (n=156) | -0.032 (n=154) | +0.047 (n=148) | -0.160 (n=25) | +0.000 (n=62) |
| ml · A | -0.002 (n=126) | -0.003 (n=145) | -0.002 (n=150) | -0.000 (n=146) | +0.000 (n=30) | -0.005 (n=70) |
| ml · B | -0.006 (n=136) | -0.002 (n=166) | -0.002 (n=162) | -0.000 (n=147) | -0.003 (n=25) | -0.001 (n=79) |
| total · T | +0.957 (n=93) | +0.305 (n=118) | +0.107 (n=122) | +0.025 (n=122) | -0.143 (n=21) | +0.222 (n=63) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 257 | -0.260 (-0.81) | – | – | – |
| spread · A · D | 286 | -0.161 (-0.59) | – | – | – |
| spread · B · E | 257 | -0.300 (-1.07) | – | – | – |
| spread · B · D | 286 | -0.231 (-0.86) | – | – | – |
| ml · A · E | 257 | – | 0.2250 | 0.2134 | +0.0116 (2.74) |
| ml · A · D | 286 | – | 0.2232 | 0.2131 | +0.0102 (2.24) |
| ml · B · E | 257 | – | 0.2250 | 0.2134 | +0.0116 (2.27) |
| ml · B · D | 286 | – | 0.2239 | 0.2131 | +0.0108 (2.26) |
| total · T · E | 257 | +0.149 (0.46) | – | – | – |
| total · T · D | 286 | -0.297 (-1.03) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._