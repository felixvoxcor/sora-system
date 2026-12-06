# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **261** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -2% | 73 · -3% | 115 · -7% | 171 · -17% | 200 · -13% | 32 · -11% |
| H6 | 39 · -13% | 78 · -12% | 137 · -4% | 201 · -8% | 223 · -8% | 38 · -5% |
| D | 47 · -7% | 85 · -8% | 136 · -3% | 191 · -5% | 231 · -4% | 30 · +2% |
| L | 51 · -22% | 90 · -11% | 128 · -0% | 187 · +1% | 220 · -1% | 38 · -29% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 50 · +15% | 12 · -4%* |
| D+fade | 27 · -16%* | 42 · -14% | 58 · -9% | 71 · -9% | 72 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 75 · -11% | 119 · -4% | 179 · -11% | 206 · -8% | 26 · -34%* |
| H6 | 57 · -0% | 93 · -4% | 140 · -8% | 203 · -9% | 234 · -9% | 27 · -36%* |
| D | 52 · +2% | 91 · -2% | 139 · -3% | 203 · -8% | 243 · -8% | 18 · -36%* |
| L | 46 · -9% | 84 · -1% | 130 · -10% | 177 · -6% | 219 · -9% | 39 · -27% |
| D+conf | 6 · -5%* | 14 · -5%* | 22 · +4%* | 39 · -2% | 50 · -1% | 2 · -100%* |
| D+fade | 22 · +3%* | 35 · -3% | 56 · -9% | 73 · -17% | 78 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 73 · -11% | 110 · -11% | 168 · -11% | 202 · -14% | 30 · +6% |
| H6 | 50 · -28% | 91 · -11% | 130 · -13% | 204 · -5% | 228 · -4% | 33 · -2% |
| D | 50 · -28% | 92 · -17% | 135 · -10% | 196 · -4% | 231 · -3% | 30 · -31% |
| L | 60 · -29% | 92 · -17% | 131 · -8% | 190 · -0% | 223 · -2% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 27 · +33%* | 42 · +23% | 53 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 52 · -25% | 65 · -34% | 85 · -30% | 87 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -12% | 78 · -14% | 122 · -11% | 180 · -13% | 202 · -14% | 30 · -23% |
| H6 | 59 · -19% | 102 · -12% | 152 · -7% | 212 · -11% | 235 · -7% | 26 · -24%* |
| D | 53 · +1% | 90 · -6% | 146 · -1% | 212 · -6% | 232 · -7% | 29 · -19%* |
| L | 52 · +13% | 82 · -9% | 132 · -9% | 191 · -10% | 225 · -12% | 32 · +33% |
| D+conf | 3 · +92%* | 8 · +10%* | 21 · -16%* | 37 · -11% | 41 · -3% | 16 · -6%* |
| D+fade | 35 · -29% | 50 · -18% | 72 · -15% | 90 · -17% | 93 · -20% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 63 · -15% | 87 · -8% | 131 · -2% | 182 · +2% | 50 · -35% |
| H6 | 21 · -28%* | 67 · -29% | 106 · -17% | 146 · -6% | 201 · -8% | 60 · -1% |
| D | 21 · -36%* | 71 · -19% | 111 · -10% | 157 · -12% | 205 · -6% | 56 · +5% |
| L | 22 · -48%* | 74 · -15% | 112 · -8% | 161 · -12% | 204 · -6% | 54 · -19% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 46 · +29% | 23 · +24%* |
| D+fade | 14 · -32%* | 39 · -31% | 57 · -16% | 72 · -23% | 79 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.209 (n=115) | +0.044 (n=137) | -0.015 (n=136) | -0.039 (n=128) | -0.040 (n=25) | -0.103 (n=58) |
| spread · B | +0.034 (n=119) | -0.014 (n=140) | -0.029 (n=139) | +0.031 (n=130) | -0.182 (n=22) | +0.036 (n=56) |
| ml · A | -0.000 (n=110) | -0.002 (n=130) | -0.001 (n=135) | -0.000 (n=131) | +0.002 (n=27) | -0.004 (n=65) |
| ml · B | -0.005 (n=122) | -0.002 (n=152) | -0.003 (n=146) | -0.001 (n=132) | -0.005 (n=21) | -0.001 (n=72) |
| total · T | +0.977 (n=87) | +0.368 (n=106) | +0.126 (n=111) | +0.009 (n=112) | -0.143 (n=21) | +0.246 (n=57) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 232 | -0.152 (-0.46) | – | – | – |
| spread · A · D | 261 | -0.060 (-0.22) | – | – | – |
| spread · B · E | 232 | -0.267 (-0.92) | – | – | – |
| spread · B · D | 261 | -0.191 (-0.67) | – | – | – |
| ml · A · E | 232 | – | 0.2194 | 0.2094 | +0.0100 (2.25) |
| ml · A · D | 261 | – | 0.2181 | 0.2093 | +0.0088 (1.85) |
| ml · B · E | 232 | – | 0.2178 | 0.2094 | +0.0083 (1.61) |
| ml · B · D | 261 | – | 0.2171 | 0.2093 | +0.0078 (1.65) |
| total · T · E | 232 | +0.273 (0.79) | – | – | – |
| total · T · D | 261 | -0.203 (-0.65) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._