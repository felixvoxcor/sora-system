# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **287** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -2% | 84 · -11% | 133 · -12% | 191 · -20% | 224 · -15% | 34 · -5% |
| H6 | 43 · -16% | 89 · -17% | 155 · -8% | 222 · -10% | 247 · -9% | 40 · -5% |
| D | 51 · -14% | 99 · -14% | 154 · -6% | 211 · -7% | 255 · -6% | 32 · +1% |
| L | 59 · -32% | 104 · -16% | 144 · -5% | 209 · -2% | 243 · -4% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 42 · +28% | 55 · +12% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 65 · -10% | 78 · -10% | 79 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 50 · -24% | 85 · -12% | 133 · -7% | 199 · -12% | 228 · -8% | 30 · -24% |
| H6 | 65 · -4% | 104 · -7% | 157 · -8% | 224 · -9% | 256 · -9% | 31 · -31% |
| D | 60 · -2% | 104 · -5% | 155 · -4% | 226 · -8% | 266 · -8% | 21 · -27%* |
| L | 54 · -16% | 96 · -5% | 149 · -11% | 199 · -6% | 242 · -9% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 43 · -6% | 54 · -4% | 3 · -36%* |
| D+fade | 25 · -1%* | 40 · -5% | 62 · -8% | 81 · -16% | 86 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -29% | 85 · -17% | 127 · -16% | 189 · -14% | 224 · -16% | 34 · +17% |
| H6 | 56 · -31% | 100 · -15% | 146 · -17% | 225 · -8% | 251 · -5% | 36 · -6% |
| D | 55 · -30% | 105 · -22% | 151 · -13% | 219 · -6% | 255 · -5% | 32 · -30% |
| L | 69 · -33% | 105 · -23% | 147 · -11% | 214 · -3% | 247 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 47 · +17% | 58 · +16% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 93 · -29% | 95 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 53 · -16% | 87 · -19% | 137 · -14% | 200 · -14% | 225 · -14% | 33 · -30% |
| H6 | 66 · -22% | 114 · -14% | 167 · -11% | 234 · -12% | 259 · -9% | 28 · -13%* |
| D | 60 · -4% | 101 · -8% | 163 · -4% | 233 · -8% | 257 · -8% | 30 · -13% |
| L | 61 · +2% | 94 · -12% | 148 · -11% | 213 · -10% | 249 · -12% | 34 · +26% |
| D+conf | 4 · +89%* | 10 · +6%* | 25 · -22%* | 42 · -14% | 46 · -7% | 16 · -6%* |
| D+fade | 37 · -28% | 55 · -14% | 79 · -14% | 99 · -16% | 102 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 21 · -18%* | 66 · -16% | 93 · -10% | 139 · -4% | 198 · +0% | 60 · -33% |
| H6 | 23 · -34%* | 75 · -29% | 118 · -19% | 160 · -8% | 221 · -11% | 66 · -2% |
| D | 24 · -44%* | 78 · -19% | 122 · -12% | 170 · -15% | 224 · -8% | 63 · -3% |
| L | 26 · -56%* | 81 · -15% | 122 · -9% | 175 · -14% | 225 · -8% | 59 · -23% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 16 · -40%* | 44 · -30% | 63 · -18% | 80 · -26% | 89 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.165 (n=133) | +0.000 (n=155) | -0.032 (n=154) | -0.028 (n=144) | -0.036 (n=28) | -0.108 (n=65) |
| spread · B | +0.000 (n=133) | +0.000 (n=157) | -0.032 (n=155) | +0.047 (n=149) | -0.160 (n=25) | +0.000 (n=62) |
| ml · A | -0.002 (n=127) | -0.003 (n=146) | -0.002 (n=151) | -0.000 (n=147) | +0.000 (n=30) | -0.005 (n=70) |
| ml · B | -0.006 (n=137) | -0.002 (n=167) | -0.002 (n=163) | -0.000 (n=148) | -0.003 (n=25) | -0.001 (n=79) |
| total · T | +0.957 (n=93) | +0.305 (n=118) | +0.107 (n=122) | +0.025 (n=122) | -0.143 (n=21) | +0.222 (n=63) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 258 | -0.265 (-0.83) | – | – | – |
| spread · A · D | 287 | -0.165 (-0.60) | – | – | – |
| spread · B · E | 258 | -0.302 (-1.08) | – | – | – |
| spread · B · D | 287 | -0.233 (-0.87) | – | – | – |
| ml · A · E | 258 | – | 0.2245 | 0.2128 | +0.0118 (2.79) |
| ml · A · D | 287 | – | 0.2229 | 0.2125 | +0.0103 (2.29) |
| ml · B · E | 258 | – | 0.2245 | 0.2128 | +0.0117 (2.30) |
| ml · B · D | 287 | – | 0.2234 | 0.2125 | +0.0109 (2.29) |
| total · T · E | 258 | +0.140 (0.43) | – | – | – |
| total · T · D | 287 | -0.297 (-1.03) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._