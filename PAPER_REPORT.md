# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **282** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · +0% | 81 · -8% | 129 · -10% | 186 · -19% | 219 · -14% | 34 · -5% |
| H6 | 42 · -14% | 86 · -14% | 151 · -5% | 217 · -9% | 242 · -8% | 40 · -5% |
| D | 50 · -13% | 96 · -11% | 150 · -5% | 206 · -6% | 250 · -5% | 32 · +1% |
| L | 57 · -30% | 101 · -13% | 141 · -3% | 204 · -0% | 238 · -2% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 41 · +31% | 54 · +14% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 64 · -11% | 77 · -11% | 78 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 48 · -20% | 83 · -10% | 128 · -5% | 194 · -10% | 223 · -7% | 30 · -24% |
| H6 | 63 · -1% | 102 · -5% | 152 · -6% | 219 · -8% | 251 · -7% | 31 · -31% |
| D | 58 · +2% | 101 · -4% | 151 · -3% | 221 · -7% | 261 · -7% | 21 · -27%* |
| L | 52 · -12% | 93 · -4% | 144 · -9% | 194 · -5% | 237 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 42 · -4% | 53 · -3% | 3 · -36%* |
| D+fade | 25 · -1%* | 39 · -8% | 61 · -10% | 80 · -17% | 85 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -26% | 82 · -14% | 123 · -14% | 185 · -12% | 220 · -15% | 33 · +15% |
| H6 | 54 · -28% | 98 · -13% | 143 · -15% | 221 · -7% | 246 · -4% | 36 · -6% |
| D | 53 · -28% | 102 · -20% | 148 · -11% | 214 · -5% | 250 · -4% | 32 · -30% |
| L | 67 · -31% | 102 · -21% | 144 · -9% | 209 · -2% | 242 · -3% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 46 · +20% | 57 · +18% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 92 · -31% | 94 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · -13% | 84 · -16% | 132 · -14% | 195 · -13% | 220 · -14% | 33 · -30% |
| H6 | 64 · -19% | 111 · -16% | 162 · -11% | 229 · -12% | 254 · -9% | 28 · -13%* |
| D | 58 · -1% | 98 · -9% | 158 · -4% | 228 · -8% | 252 · -8% | 30 · -13% |
| L | 59 · +6% | 91 · -14% | 143 · -11% | 208 · -10% | 244 · -12% | 34 · +26% |
| D+conf | 4 · +89%* | 10 · +6%* | 24 · -19%* | 41 · -12% | 45 · -5% | 16 · -6%* |
| D+fade | 37 · -28% | 54 · -20% | 78 · -19% | 98 · -20% | 101 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 65 · -15% | 92 · -9% | 138 · -3% | 196 · +1% | 57 · -30% |
| H6 | 22 · -31%* | 74 · -28% | 116 · -18% | 158 · -7% | 218 · -10% | 64 · -4% |
| D | 23 · -42%* | 77 · -18% | 121 · -11% | 167 · -13% | 221 · -7% | 61 · -3% |
| L | 25 · -54%* | 80 · -14% | 121 · -9% | 173 · -13% | 221 · -7% | 58 · -21% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 15 · -37%* | 43 · -29% | 62 · -17% | 77 · -23% | 86 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.163 (n=129) | -0.007 (n=151) | -0.040 (n=150) | -0.035 (n=141) | -0.036 (n=28) | -0.125 (n=64) |
| spread · B | +0.008 (n=128) | +0.007 (n=152) | -0.033 (n=151) | +0.042 (n=144) | -0.160 (n=25) | +0.000 (n=61) |
| ml · A | -0.002 (n=123) | -0.003 (n=143) | -0.002 (n=148) | -0.000 (n=144) | +0.000 (n=30) | -0.005 (n=70) |
| ml · B | -0.006 (n=132) | -0.002 (n=162) | -0.002 (n=158) | -0.001 (n=143) | -0.003 (n=24) | -0.001 (n=78) |
| total · T | +1.000 (n=92) | +0.310 (n=116) | +0.116 (n=121) | +0.025 (n=121) | -0.143 (n=21) | +0.242 (n=62) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 253 | -0.211 (-0.66) | – | – | – |
| spread · A · D | 282 | -0.135 (-0.49) | – | – | – |
| spread · B · E | 253 | -0.221 (-0.78) | – | – | – |
| spread · B · D | 282 | -0.168 (-0.61) | – | – | – |
| ml · A · E | 253 | – | 0.2216 | 0.2110 | +0.0106 (2.49) |
| ml · A · D | 282 | – | 0.2202 | 0.2107 | +0.0095 (2.08) |
| ml · B · E | 253 | – | 0.2209 | 0.2110 | +0.0099 (1.97) |
| ml · B · D | 282 | – | 0.2202 | 0.2107 | +0.0095 (2.04) |
| total · T · E | 253 | +0.233 (0.70) | – | – | – |
| total · T · D | 282 | -0.226 (-0.77) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._