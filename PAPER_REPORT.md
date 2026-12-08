# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **272** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 34 · +1% | 76 · -5% | 121 · -8% | 178 · -18% | 210 · -14% | 33 · -8% |
| H6 | 40 · -10% | 80 · -12% | 142 · -5% | 208 · -8% | 232 · -8% | 40 · -5% |
| D | 48 · -9% | 89 · -10% | 141 · -4% | 197 · -5% | 240 · -5% | 32 · +1% |
| L | 54 · -26% | 94 · -13% | 133 · -1% | 194 · +0% | 228 · -2% | 41 · -25% |
| D+conf | 6 · +26%* | 14 · +23%* | 26 · +41%* | 39 · +33% | 52 · +15% | 12 · -4%* |
| D+fade | 28 · -19%* | 44 · -18% | 60 · -12% | 73 · -12% | 74 · -13% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -21% | 80 · -9% | 124 · -3% | 187 · -10% | 214 · -7% | 29 · -28%* |
| H6 | 60 · +1% | 99 · -4% | 148 · -6% | 212 · -7% | 243 · -7% | 29 · -40%* |
| D | 55 · +4% | 97 · -2% | 146 · -2% | 213 · -7% | 253 · -7% | 19 · -40%* |
| L | 50 · -9% | 89 · -2% | 138 · -9% | 186 · -5% | 228 · -8% | 41 · -26% |
| D+conf | 7 · +9%* | 16 · -5%* | 24 · +3%* | 41 · -2% | 52 · -1% | 2 · -100%* |
| D+fade | 24 · +3%* | 38 · -5% | 60 · -9% | 78 · -18% | 83 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 77 · -14% | 115 · -14% | 175 · -14% | 210 · -17% | 33 · +15% |
| H6 | 51 · -29% | 93 · -13% | 135 · -15% | 212 · -7% | 236 · -6% | 36 · -6% |
| D | 50 · -28% | 97 · -20% | 140 · -13% | 204 · -6% | 240 · -5% | 32 · -30% |
| L | 63 · -30% | 97 · -20% | 136 · -11% | 199 · -3% | 232 · -5% | 36 · -10% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 53 · -26% | 66 · -35% | 88 · -33% | 90 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -12% | 81 · -15% | 129 · -14% | 189 · -15% | 212 · -16% | 31 · -25% |
| H6 | 61 · -18% | 108 · -15% | 159 · -10% | 222 · -14% | 246 · -10% | 26 · -24%* |
| D | 55 · +1% | 95 · -8% | 153 · -4% | 222 · -9% | 243 · -10% | 29 · -19%* |
| L | 56 · +8% | 88 · -13% | 138 · -11% | 200 · -12% | 235 · -14% | 33 · +29% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 36 · -26% | 53 · -19% | 77 · -18% | 96 · -20% | 99 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 90 · -11% | 136 · -5% | 190 · +1% | 53 · -28% |
| H6 | 22 · -31%* | 71 · -30% | 112 · -18% | 153 · -8% | 211 · -10% | 61 · -3% |
| D | 23 · -42%* | 75 · -18% | 117 · -12% | 163 · -13% | 214 · -7% | 58 · +2% |
| L | 25 · -54%* | 78 · -17% | 117 · -9% | 167 · -13% | 213 · -7% | 56 · -18% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 23 · +24%* |
| D+fade | 15 · -37%* | 42 · -27% | 60 · -14% | 75 · -21% | 82 · -16% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.190 (n=121) | +0.000 (n=142) | -0.043 (n=141) | -0.038 (n=133) | -0.038 (n=26) | -0.133 (n=60) |
| spread · B | +0.008 (n=124) | +0.007 (n=148) | -0.034 (n=146) | +0.043 (n=138) | -0.167 (n=24) | +0.000 (n=60) |
| ml · A | -0.002 (n=115) | -0.004 (n=135) | -0.002 (n=140) | -0.000 (n=136) | -0.000 (n=28) | -0.005 (n=66) |
| ml · B | -0.006 (n=129) | -0.002 (n=159) | -0.003 (n=153) | -0.001 (n=138) | -0.005 (n=22) | -0.001 (n=77) |
| total · T | +1.044 (n=90) | +0.330 (n=112) | +0.128 (n=117) | +0.026 (n=117) | -0.143 (n=21) | +0.233 (n=60) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 243 | -0.236 (-0.73) | – | – | – |
| spread · A · D | 272 | -0.141 (-0.51) | – | – | – |
| spread · B · E | 243 | -0.327 (-1.16) | – | – | – |
| spread · B · D | 272 | -0.257 (-0.95) | – | – | – |
| ml · A · E | 243 | – | 0.2204 | 0.2095 | +0.0109 (2.54) |
| ml · A · D | 272 | – | 0.2190 | 0.2092 | +0.0098 (2.13) |
| ml · B · E | 243 | – | 0.2198 | 0.2095 | +0.0103 (2.01) |
| ml · B · D | 272 | – | 0.2191 | 0.2092 | +0.0099 (2.07) |
| total · T · E | 243 | +0.240 (0.71) | – | – | – |
| total · T · D | 272 | -0.224 (-0.75) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._