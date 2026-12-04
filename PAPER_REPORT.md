# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **257** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 31 · -2% | 71 · -3% | 112 · -8% | 168 · -18% | 196 · -14% | 32 · -11% |
| H6 | 37 · -13% | 76 · -13% | 134 · -5% | 198 · -9% | 220 · -8% | 37 · -2% |
| D | 45 · -7% | 83 · -8% | 133 · -4% | 187 · -5% | 227 · -4% | 30 · +2% |
| L | 49 · -22% | 88 · -11% | 125 · -1% | 183 · +1% | 216 · -1% | 38 · -29% |
| D+conf | 5 · +14%* | 12 · +12%* | 24 · +36%* | 37 · +30% | 49 · +14% | 12 · -4%* |
| D+fade | 26 · -12%* | 41 · -12% | 57 · -7% | 70 · -8% | 71 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -29% | 73 · -14% | 117 · -5% | 177 · -13% | 203 · -9% | 25 · -31%* |
| H6 | 55 · -4% | 91 · -6% | 138 · -9% | 200 · -10% | 230 · -9% | 27 · -36%* |
| D | 50 · -1% | 89 · -4% | 137 · -4% | 200 · -9% | 239 · -8% | 18 · -36%* |
| L | 45 · -11% | 82 · -3% | 128 · -11% | 174 · -6% | 215 · -9% | 39 · -27% |
| D+conf | 5 · -23%* | 13 · -12%* | 21 · -0%* | 38 · -4% | 49 · -2% | 2 · -100%* |
| D+fade | 22 · +3%* | 35 · -3% | 56 · -9% | 72 · -16% | 76 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -25% | 70 · -11% | 107 · -11% | 165 · -11% | 199 · -14% | 29 · +0%* |
| H6 | 49 · -26% | 89 · -12% | 127 · -13% | 201 · -4% | 225 · -3% | 32 · +1% |
| D | 49 · -27% | 91 · -16% | 132 · -10% | 192 · -3% | 227 · -2% | 30 · -31% |
| L | 59 · -28% | 91 · -16% | 128 · -8% | 186 · +1% | 219 · -2% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 26 · +31%* | 41 · +22% | 52 · +19% | 8 · -67%* |
| D+fade | 34 · -30% | 51 · -23% | 64 · -33% | 84 · -30% | 86 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -12% | 76 · -15% | 120 · -11% | 178 · -13% | 198 · -13% | 30 · -23% |
| H6 | 57 · -20% | 100 · -13% | 150 · -7% | 209 · -11% | 231 · -6% | 26 · -24%* |
| D | 51 · +1% | 88 · -6% | 144 · -1% | 209 · -5% | 228 · -6% | 29 · -19%* |
| L | 51 · +11% | 80 · -9% | 130 · -9% | 188 · -9% | 221 · -11% | 32 · +33% |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 16 · -6%* |
| D+fade | 35 · -29% | 50 · -18% | 72 · -15% | 89 · -16% | 91 · -18% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 63 · -15% | 85 · -10% | 129 · -4% | 178 · +2% | 50 · -35% |
| H6 | 21 · -28%* | 67 · -29% | 106 · -17% | 143 · -7% | 197 · -8% | 60 · -1% |
| D | 21 · -36%* | 71 · -19% | 111 · -10% | 155 · -12% | 202 · -6% | 55 · +7% |
| L | 22 · -48%* | 74 · -15% | 112 · -8% | 159 · -12% | 201 · -7% | 53 · -17% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 44 · +26% | 22 · +30%* |
| D+fade | 14 · -32%* | 39 · -31% | 57 · -16% | 71 · -22% | 78 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.214 (n=112) | +0.045 (n=134) | -0.015 (n=133) | -0.040 (n=125) | -0.042 (n=24) | -0.105 (n=57) |
| spread · B | +0.026 (n=117) | -0.014 (n=138) | -0.029 (n=137) | +0.031 (n=128) | -0.190 (n=21) | +0.036 (n=56) |
| ml · A | -0.000 (n=107) | -0.002 (n=127) | -0.001 (n=132) | +0.000 (n=128) | +0.003 (n=26) | -0.004 (n=64) |
| ml · B | -0.005 (n=120) | -0.002 (n=150) | -0.003 (n=144) | -0.001 (n=130) | -0.004 (n=20) | -0.001 (n=72) |
| total · T | +0.953 (n=85) | +0.368 (n=106) | +0.126 (n=111) | +0.009 (n=112) | -0.143 (n=21) | +0.246 (n=57) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 228 | -0.174 (-0.52) | – | – | – |
| spread · A · D | 257 | -0.050 (-0.18) | – | – | – |
| spread · B · E | 228 | -0.326 (-1.10) | – | – | – |
| spread · B · D | 257 | -0.218 (-0.76) | – | – | – |
| ml · A · E | 228 | – | 0.2188 | 0.2091 | +0.0097 (2.19) |
| ml · A · D | 257 | – | 0.2175 | 0.2094 | +0.0082 (1.71) |
| ml · B · E | 228 | – | 0.2178 | 0.2091 | +0.0087 (1.68) |
| ml · B · D | 257 | – | 0.2173 | 0.2094 | +0.0079 (1.64) |
| total · T · E | 228 | +0.227 (0.66) | – | – | – |
| total · T · D | 257 | -0.210 (-0.67) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._