# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **279** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · +0% | 79 · -6% | 127 · -8% | 184 · -18% | 217 · -13% | 33 · -8% |
| H6 | 42 · -14% | 83 · -13% | 148 · -5% | 214 · -8% | 239 · -8% | 40 · -5% |
| D | 50 · -13% | 93 · -10% | 147 · -4% | 203 · -5% | 247 · -4% | 32 · +1% |
| L | 56 · -29% | 98 · -13% | 138 · -2% | 201 · +0% | 235 · -2% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 41 · +31% | 54 · +14% | 12 · -4%* |
| D+fade | 30 · -24% | 47 · -19% | 63 · -13% | 76 · -13% | 77 · -14% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 47 · -19% | 82 · -9% | 127 · -4% | 192 · -9% | 221 · -6% | 29 · -28%* |
| H6 | 62 · +1% | 101 · -4% | 150 · -6% | 217 · -8% | 249 · -7% | 30 · -36% |
| D | 57 · +4% | 100 · -3% | 149 · -3% | 219 · -7% | 259 · -7% | 20 · -33%* |
| L | 51 · -11% | 92 · -3% | 142 · -9% | 192 · -5% | 234 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 42 · -4% | 53 · -3% | 3 · -36%* |
| D+fade | 25 · -1%* | 39 · -8% | 61 · -10% | 80 · -17% | 85 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -26% | 80 · -12% | 121 · -12% | 182 · -11% | 217 · -14% | 33 · +15% |
| H6 | 54 · -28% | 97 · -12% | 141 · -14% | 218 · -6% | 243 · -4% | 36 · -6% |
| D | 53 · -28% | 101 · -19% | 145 · -11% | 211 · -4% | 247 · -4% | 32 · -30% |
| L | 66 · -30% | 100 · -19% | 141 · -9% | 206 · -1% | 239 · -3% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 29 · +35%* | 45 · +22% | 56 · +20% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 69 · -34% | 91 · -32% | 93 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 50 · -11% | 83 · -15% | 131 · -14% | 194 · -13% | 218 · -14% | 32 · -28% |
| H6 | 63 · -18% | 110 · -15% | 161 · -10% | 227 · -12% | 252 · -9% | 27 · -17%* |
| D | 57 · +1% | 97 · -8% | 157 · -3% | 226 · -8% | 249 · -8% | 30 · -13% |
| L | 58 · +8% | 90 · -13% | 142 · -10% | 205 · -10% | 241 · -13% | 34 · +26% |
| D+conf | 4 · +89%* | 10 · +6%* | 24 · -19%* | 41 · -12% | 45 · -5% | 16 · -6%* |
| D+fade | 37 · -28% | 54 · -20% | 78 · -19% | 97 · -21% | 100 · -23% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 91 · -10% | 137 · -4% | 194 · +1% | 56 · -28% |
| H6 | 22 · -31%* | 73 · -30% | 115 · -19% | 157 · -8% | 216 · -10% | 63 · -6% |
| D | 23 · -42%* | 76 · -19% | 120 · -12% | 166 · -14% | 218 · -7% | 61 · -3% |
| L | 25 · -54%* | 79 · -16% | 120 · -10% | 171 · -13% | 218 · -7% | 58 · -21% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 15 · -37%* | 43 · -29% | 62 · -17% | 77 · -23% | 85 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 129. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.173 (n=127) | +0.000 (n=148) | -0.034 (n=147) | -0.036 (n=138) | -0.036 (n=28) | -0.127 (n=63) |
| spread · B | +0.016 (n=127) | +0.013 (n=150) | -0.027 (n=149) | +0.042 (n=142) | -0.160 (n=25) | +0.000 (n=61) |
| ml · A | -0.002 (n=121) | -0.003 (n=141) | -0.002 (n=145) | -0.000 (n=141) | +0.001 (n=29) | -0.005 (n=69) |
| ml · B | -0.006 (n=131) | -0.002 (n=161) | -0.002 (n=157) | -0.001 (n=142) | -0.003 (n=24) | -0.001 (n=78) |
| total · T | +1.011 (n=91) | +0.322 (n=115) | +0.117 (n=120) | +0.025 (n=120) | -0.143 (n=21) | +0.242 (n=62) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 250 | -0.131 (-0.41) | – | – | – |
| spread · A · D | 279 | -0.078 (-0.28) | – | – | – |
| spread · B · E | 250 | -0.208 (-0.73) | – | – | – |
| spread · B · D | 279 | -0.155 (-0.56) | – | – | – |
| ml · A · E | 250 | – | 0.2215 | 0.2114 | +0.0102 (2.38) |
| ml · A · D | 279 | – | 0.2201 | 0.2109 | +0.0092 (2.01) |
| ml · B · E | 250 | – | 0.2208 | 0.2114 | +0.0094 (1.86) |
| ml · B · D | 279 | – | 0.2201 | 0.2109 | +0.0092 (1.96) |
| total · T · E | 250 | +0.242 (0.73) | – | – | – |
| total · T · D | 279 | -0.221 (-0.75) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._