# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **263** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -2% | 73 · -3% | 115 · -7% | 172 · -18% | 202 · -14% | 32 · -11% |
| H6 | 39 · -13% | 78 · -12% | 137 · -4% | 201 · -8% | 224 · -8% | 39 · -3% |
| D | 47 · -7% | 85 · -8% | 136 · -3% | 191 · -5% | 232 · -5% | 31 · +5% |
| L | 51 · -22% | 90 · -11% | 128 · -0% | 187 · +1% | 221 · -2% | 39 · -26% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 51 · +13% | 12 · -4%* |
| D+fade | 27 · -16%* | 42 · -14% | 58 · -9% | 71 · -9% | 72 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 76 · -12% | 120 · -5% | 181 · -11% | 208 · -8% | 26 · -34%* |
| H6 | 57 · -0% | 94 · -5% | 142 · -8% | 205 · -9% | 236 · -9% | 27 · -36%* |
| D | 52 · +2% | 92 · -3% | 141 · -3% | 205 · -8% | 245 · -8% | 18 · -36%* |
| L | 47 · -11% | 85 · -2% | 132 · -10% | 179 · -6% | 221 · -9% | 39 · -27% |
| D+conf | 6 · -5%* | 15 · -11%* | 23 · -1%* | 40 · -4% | 51 · -3% | 2 · -100%* |
| D+fade | 22 · +3%* | 35 · -3% | 57 · -7% | 74 · -16% | 79 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -27% | 73 · -11% | 110 · -11% | 169 · -12% | 204 · -15% | 30 · +6% |
| H6 | 50 · -28% | 91 · -11% | 130 · -13% | 205 · -5% | 229 · -4% | 34 · -0% |
| D | 50 · -28% | 92 · -17% | 135 · -10% | 197 · -5% | 232 · -4% | 31 · -28% |
| L | 60 · -29% | 92 · -17% | 131 · -8% | 191 · -1% | 224 · -3% | 35 · -8% |
| D+conf | 4 · -5%* | 17 · +20%* | 27 · +33%* | 42 · +23% | 53 · +21% | 8 · -67%* |
| D+fade | 35 · -32% | 52 · -25% | 65 · -34% | 86 · -31% | 88 · -31% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -12% | 79 · -15% | 124 · -12% | 182 · -13% | 204 · -14% | 30 · -23% |
| H6 | 59 · -19% | 103 · -13% | 153 · -8% | 214 · -11% | 237 · -7% | 26 · -24%* |
| D | 53 · +1% | 91 · -7% | 147 · -2% | 214 · -6% | 234 · -7% | 29 · -19%* |
| L | 53 · +11% | 83 · -10% | 133 · -10% | 193 · -10% | 227 · -12% | 32 · +33% |
| D+conf | 3 · +92%* | 9 · -3%* | 22 · -19%* | 39 · -12% | 43 · -5% | 16 · -6%* |
| D+fade | 35 · -29% | 50 · -18% | 72 · -15% | 90 · -17% | 93 · -20% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 64 · -17% | 88 · -9% | 132 · -3% | 183 · +1% | 51 · -32% |
| H6 | 21 · -28%* | 68 · -30% | 107 · -18% | 147 · -7% | 202 · -8% | 61 · -3% |
| D | 22 · -39%* | 72 · -20% | 112 · -11% | 158 · -13% | 206 · -6% | 57 · +4% |
| L | 23 · -50%* | 75 · -16% | 113 · -9% | 162 · -13% | 206 · -6% | 54 · -19% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 46 · +29% | 23 · +24%* |
| D+fade | 14 · -32%* | 39 · -31% | 57 · -16% | 72 · -23% | 79 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.209 (n=115) | +0.044 (n=137) | -0.015 (n=136) | -0.039 (n=128) | -0.040 (n=25) | -0.103 (n=58) |
| spread · B | +0.042 (n=120) | -0.014 (n=142) | -0.028 (n=141) | +0.030 (n=132) | -0.174 (n=23) | +0.035 (n=57) |
| ml · A | -0.000 (n=110) | -0.002 (n=130) | -0.001 (n=135) | -0.000 (n=131) | +0.002 (n=27) | -0.004 (n=65) |
| ml · B | -0.005 (n=124) | -0.002 (n=153) | -0.003 (n=147) | -0.001 (n=133) | -0.005 (n=22) | -0.001 (n=72) |
| total · T | +0.989 (n=88) | +0.374 (n=107) | +0.143 (n=112) | +0.027 (n=113) | -0.143 (n=21) | +0.246 (n=57) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 234 | -0.174 (-0.53) | – | – | – |
| spread · A · D | 263 | -0.071 (-0.25) | – | – | – |
| spread · B · E | 234 | -0.315 (-1.08) | – | – | – |
| spread · B · D | 263 | -0.240 (-0.85) | – | – | – |
| ml · A · E | 234 | – | 0.2185 | 0.2086 | +0.0100 (2.28) |
| ml · A · D | 263 | – | 0.2174 | 0.2086 | +0.0088 (1.87) |
| ml · B · E | 234 | – | 0.2172 | 0.2086 | +0.0086 (1.67) |
| ml · B · D | 263 | – | 0.2167 | 0.2086 | +0.0082 (1.72) |
| total · T · E | 234 | +0.240 (0.70) | – | – | – |
| total · T · D | 263 | -0.230 (-0.74) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._