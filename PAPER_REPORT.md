# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **273** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 34 · +1% | 76 · -5% | 122 · -9% | 179 · -19% | 211 · -14% | 33 · -8% |
| H6 | 41 · -12% | 81 · -13% | 143 · -5% | 209 · -9% | 233 · -8% | 40 · -5% |
| D | 49 · -11% | 90 · -11% | 142 · -5% | 198 · -6% | 241 · -5% | 32 · +1% |
| L | 55 · -28% | 95 · -14% | 134 · -2% | 195 · -0% | 229 · -3% | 41 · -25% |
| D+conf | 6 · +26%* | 14 · +23%* | 26 · +41%* | 39 · +33% | 52 · +15% | 12 · -4%* |
| D+fade | 29 · -21%* | 45 · -20% | 61 · -13% | 74 · -13% | 75 · -14% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -21% | 80 · -9% | 124 · -3% | 187 · -10% | 215 · -7% | 29 · -28%* |
| H6 | 60 · +1% | 99 · -4% | 148 · -6% | 213 · -8% | 244 · -8% | 29 · -40%* |
| D | 55 · +4% | 97 · -2% | 146 · -2% | 214 · -7% | 254 · -7% | 19 · -40%* |
| L | 50 · -9% | 89 · -2% | 138 · -9% | 187 · -5% | 229 · -9% | 41 · -26% |
| D+conf | 7 · +9%* | 16 · -5%* | 24 · +3%* | 41 · -2% | 52 · -1% | 2 · -100%* |
| D+fade | 24 · +3%* | 38 · -5% | 60 · -9% | 78 · -18% | 83 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 77 · -14% | 116 · -15% | 176 · -15% | 211 · -17% | 33 · +15% |
| H6 | 52 · -31% | 94 · -14% | 136 · -16% | 213 · -7% | 237 · -6% | 36 · -6% |
| D | 51 · -30% | 98 · -21% | 141 · -13% | 205 · -7% | 241 · -6% | 32 · -30% |
| L | 64 · -31% | 98 · -20% | 137 · -11% | 200 · -4% | 233 · -5% | 36 · -10% |
| D+conf | 4 · -5%* | 18 · +21%* | 28 · +33%* | 43 · +24% | 54 · +21% | 8 · -67%* |
| D+fade | 36 · -34% | 54 · -27% | 67 · -36% | 89 · -34% | 91 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -12% | 81 · -15% | 129 · -14% | 189 · -15% | 213 · -16% | 31 · -25% |
| H6 | 61 · -18% | 108 · -15% | 159 · -10% | 222 · -14% | 247 · -10% | 26 · -24%* |
| D | 55 · +1% | 95 · -8% | 153 · -4% | 222 · -9% | 244 · -10% | 29 · -19%* |
| L | 56 · +8% | 88 · -13% | 138 · -11% | 200 · -12% | 236 · -15% | 33 · +29% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 36 · -26% | 53 · -19% | 77 · -18% | 96 · -20% | 99 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 90 · -11% | 136 · -5% | 191 · +2% | 53 · -28% |
| H6 | 22 · -31%* | 71 · -30% | 112 · -18% | 154 · -7% | 212 · -9% | 61 · -3% |
| D | 23 · -42%* | 75 · -18% | 117 · -12% | 163 · -13% | 215 · -7% | 58 · +2% |
| L | 25 · -54%* | 78 · -17% | 117 · -9% | 168 · -13% | 214 · -6% | 56 · -18% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 23 · +24%* |
| D+fade | 15 · -37%* | 42 · -27% | 60 · -14% | 75 · -21% | 83 · -15% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.172 (n=122) | +0.000 (n=143) | -0.042 (n=142) | -0.037 (n=134) | -0.038 (n=26) | -0.131 (n=61) |
| spread · B | +0.008 (n=124) | +0.007 (n=148) | -0.034 (n=146) | +0.043 (n=138) | -0.167 (n=24) | +0.000 (n=60) |
| ml · A | -0.002 (n=116) | -0.004 (n=136) | -0.003 (n=141) | -0.000 (n=137) | -0.000 (n=28) | -0.005 (n=67) |
| ml · B | -0.006 (n=129) | -0.002 (n=159) | -0.003 (n=153) | -0.001 (n=138) | -0.005 (n=22) | -0.001 (n=77) |
| total · T | +1.044 (n=90) | +0.330 (n=112) | +0.128 (n=117) | +0.026 (n=117) | -0.143 (n=21) | +0.233 (n=60) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 244 | -0.246 (-0.77) | – | – | – |
| spread · A · D | 273 | -0.153 (-0.56) | – | – | – |
| spread · B · E | 244 | -0.321 (-1.14) | – | – | – |
| spread · B · D | 273 | -0.258 (-0.95) | – | – | – |
| ml · A · E | 244 | – | 0.2204 | 0.2093 | +0.0111 (2.60) |
| ml · A · D | 273 | – | 0.2191 | 0.2089 | +0.0101 (2.20) |
| ml · B · E | 244 | – | 0.2195 | 0.2093 | +0.0102 (1.99) |
| ml · B · D | 273 | – | 0.2188 | 0.2089 | +0.0099 (2.08) |
| total · T · E | 244 | +0.241 (0.72) | – | – | – |
| total · T · D | 273 | -0.219 (-0.73) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._