# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **283** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -2% | 82 · -9% | 130 · -10% | 187 · -19% | 220 · -14% | 34 · -5% |
| H6 | 43 · -16% | 87 · -15% | 152 · -6% | 218 · -9% | 243 · -8% | 40 · -5% |
| D | 51 · -14% | 97 · -12% | 151 · -5% | 207 · -6% | 251 · -5% | 32 · +1% |
| L | 58 · -31% | 102 · -14% | 142 · -3% | 205 · -1% | 239 · -3% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 41 · +31% | 54 · +14% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 64 · -11% | 77 · -11% | 78 · -12% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 49 · -22% | 84 · -11% | 129 · -5% | 195 · -11% | 224 · -7% | 30 · -24% |
| H6 | 64 · -2% | 103 · -6% | 153 · -7% | 220 · -8% | 252 · -8% | 31 · -31% |
| D | 59 · +0% | 102 · -5% | 152 · -4% | 222 · -7% | 262 · -7% | 21 · -27%* |
| L | 53 · -14% | 94 · -5% | 145 · -10% | 195 · -5% | 238 · -8% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 42 · -4% | 53 · -3% | 3 · -36%* |
| D+fade | 25 · -1%* | 39 · -8% | 61 · -10% | 80 · -17% | 85 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 42 · -27% | 83 · -15% | 124 · -14% | 186 · -12% | 221 · -15% | 33 · +15% |
| H6 | 55 · -29% | 99 · -14% | 144 · -16% | 222 · -7% | 247 · -5% | 36 · -6% |
| D | 54 · -29% | 103 · -20% | 149 · -12% | 215 · -5% | 251 · -4% | 32 · -30% |
| L | 68 · -32% | 103 · -22% | 145 · -10% | 210 · -2% | 243 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 46 · +20% | 57 · +18% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 92 · -31% | 94 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 52 · -15% | 85 · -17% | 133 · -15% | 196 · -14% | 221 · -15% | 33 · -30% |
| H6 | 65 · -21% | 112 · -17% | 163 · -11% | 230 · -12% | 255 · -9% | 28 · -13%* |
| D | 59 · -3% | 99 · -10% | 159 · -5% | 229 · -8% | 253 · -8% | 30 · -13% |
| L | 60 · +4% | 92 · -15% | 144 · -11% | 209 · -10% | 245 · -13% | 34 · +26% |
| D+conf | 4 · +89%* | 10 · +6%* | 24 · -19%* | 41 · -12% | 45 · -5% | 16 · -6%* |
| D+fade | 37 · -28% | 54 · -20% | 78 · -19% | 98 · -20% | 101 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 65 · -15% | 92 · -9% | 138 · -3% | 196 · +1% | 58 · -31% |
| H6 | 22 · -31%* | 74 · -28% | 116 · -18% | 158 · -7% | 219 · -10% | 64 · -4% |
| D | 23 · -42%* | 77 · -18% | 121 · -11% | 168 · -14% | 222 · -7% | 61 · -3% |
| L | 25 · -54%* | 80 · -14% | 121 · -9% | 173 · -13% | 222 · -7% | 58 · -21% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 47 · +26% | 24 · +19%* |
| D+fade | 15 · -37%* | 43 · -29% | 62 · -17% | 78 · -24% | 87 · -19% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.162 (n=130) | -0.007 (n=152) | -0.040 (n=151) | -0.035 (n=142) | -0.036 (n=28) | -0.125 (n=64) |
| spread · B | +0.008 (n=129) | +0.007 (n=153) | -0.033 (n=152) | +0.041 (n=145) | -0.160 (n=25) | +0.000 (n=61) |
| ml · A | -0.002 (n=124) | -0.003 (n=144) | -0.002 (n=149) | -0.000 (n=145) | +0.000 (n=30) | -0.005 (n=70) |
| ml · B | -0.006 (n=133) | -0.002 (n=163) | -0.002 (n=159) | -0.001 (n=144) | -0.003 (n=24) | -0.001 (n=78) |
| total · T | +1.000 (n=92) | +0.310 (n=116) | +0.116 (n=121) | +0.025 (n=121) | -0.143 (n=21) | +0.242 (n=62) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 254 | -0.238 (-0.74) | – | – | – |
| spread · A · D | 283 | -0.155 (-0.56) | – | – | – |
| spread · B · E | 254 | -0.264 (-0.94) | – | – | – |
| spread · B · D | 283 | -0.209 (-0.77) | – | – | – |
| ml · A · E | 254 | – | 0.2218 | 0.2108 | +0.0110 (2.58) |
| ml · A · D | 283 | – | 0.2204 | 0.2105 | +0.0099 (2.16) |
| ml · B · E | 254 | – | 0.2217 | 0.2108 | +0.0109 (2.13) |
| ml · B · D | 283 | – | 0.2209 | 0.2105 | +0.0104 (2.19) |
| total · T · E | 254 | +0.231 (0.70) | – | – | – |
| total · T · D | 283 | -0.230 (-0.78) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._