# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **258** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 32 · +1% | 72 · -2% | 113 · -7% | 169 · -18% | 197 · -14% | 32 · -11% |
| H6 | 38 · -10% | 77 · -11% | 135 · -4% | 199 · -8% | 221 · -8% | 37 · -2% |
| D | 46 · -5% | 84 · -7% | 134 · -3% | 188 · -5% | 228 · -4% | 30 · +2% |
| L | 50 · -20% | 89 · -10% | 126 · -0% | 184 · +1% | 217 · -1% | 38 · -29% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 50 · +15% | 12 · -4%* |
| D+fade | 26 · -12%* | 41 · -12% | 57 · -7% | 70 · -8% | 71 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -26% | 74 · -12% | 118 · -5% | 178 · -12% | 204 · -8% | 25 · -31%* |
| H6 | 56 · -2% | 92 · -5% | 139 · -8% | 201 · -9% | 231 · -8% | 27 · -36%* |
| D | 51 · +1% | 90 · -3% | 138 · -4% | 201 · -8% | 240 · -7% | 18 · -36%* |
| L | 46 · -9% | 83 · -2% | 129 · -10% | 175 · -6% | 216 · -8% | 39 · -27% |
| D+conf | 6 · -5%* | 14 · -5%* | 22 · +4%* | 39 · -2% | 50 · -1% | 2 · -100%* |
| D+fade | 22 · +3%* | 35 · -3% | 56 · -9% | 72 · -16% | 76 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -25% | 71 · -9% | 108 · -10% | 166 · -10% | 200 · -13% | 29 · +0%* |
| H6 | 49 · -26% | 90 · -10% | 128 · -12% | 202 · -4% | 226 · -3% | 32 · +1% |
| D | 49 · -27% | 91 · -16% | 133 · -9% | 193 · -3% | 228 · -2% | 30 · -31% |
| L | 59 · -28% | 91 · -16% | 129 · -7% | 187 · +1% | 220 · -1% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 27 · +33%* | 42 · +23% | 53 · +21% | 8 · -67%* |
| D+fade | 34 · -30% | 51 · -23% | 64 · -33% | 84 · -30% | 86 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -10% | 77 · -13% | 121 · -10% | 179 · -12% | 199 · -12% | 30 · -23% |
| H6 | 58 · -18% | 101 · -11% | 151 · -7% | 210 · -10% | 232 · -6% | 26 · -24%* |
| D | 52 · +3% | 89 · -5% | 145 · -1% | 210 · -5% | 229 · -5% | 29 · -19%* |
| L | 52 · +13% | 81 · -8% | 131 · -8% | 189 · -9% | 222 · -11% | 32 · +33% |
| D+conf | 3 · +92%* | 8 · +10%* | 21 · -16%* | 37 · -11% | 41 · -3% | 16 · -6%* |
| D+fade | 35 · -29% | 50 · -18% | 72 · -15% | 89 · -16% | 91 · -18% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 63 · -15% | 86 · -9% | 130 · -3% | 179 · +2% | 50 · -35% |
| H6 | 21 · -28%* | 67 · -29% | 106 · -17% | 144 · -6% | 198 · -8% | 60 · -1% |
| D | 21 · -36%* | 71 · -19% | 111 · -10% | 156 · -12% | 203 · -6% | 55 · +7% |
| L | 22 · -48%* | 74 · -15% | 112 · -8% | 160 · -12% | 202 · -6% | 53 · -17% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 45 · +27% | 22 · +30%* |
| D+fade | 14 · -32%* | 39 · -31% | 57 · -16% | 71 · -22% | 78 · -17% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.221 (n=113) | +0.044 (n=135) | -0.015 (n=134) | -0.040 (n=126) | -0.040 (n=25) | -0.105 (n=57) |
| spread · B | +0.034 (n=118) | -0.014 (n=139) | -0.029 (n=138) | +0.031 (n=129) | -0.182 (n=22) | +0.036 (n=56) |
| ml · A | -0.000 (n=108) | -0.002 (n=128) | -0.001 (n=133) | -0.000 (n=129) | +0.002 (n=27) | -0.004 (n=64) |
| ml · B | -0.005 (n=121) | -0.002 (n=151) | -0.003 (n=145) | -0.001 (n=131) | -0.005 (n=21) | -0.001 (n=72) |
| total · T | +0.965 (n=86) | +0.368 (n=106) | +0.126 (n=111) | +0.009 (n=112) | -0.143 (n=21) | +0.246 (n=57) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 229 | -0.141 (-0.43) | – | – | – |
| spread · A · D | 258 | -0.036 (-0.13) | – | – | – |
| spread · B · E | 229 | -0.277 (-0.94) | – | – | – |
| spread · B · D | 258 | -0.192 (-0.68) | – | – | – |
| ml · A · E | 229 | – | 0.2186 | 0.2094 | +0.0092 (2.08) |
| ml · A · D | 258 | – | 0.2174 | 0.2095 | +0.0078 (1.65) |
| ml · B · E | 229 | – | 0.2174 | 0.2094 | +0.0079 (1.52) |
| ml · B · D | 258 | – | 0.2170 | 0.2095 | +0.0074 (1.55) |
| total · T · E | 229 | +0.253 (0.74) | – | – | – |
| total · T · D | 258 | -0.191 (-0.62) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._