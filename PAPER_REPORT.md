# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **220** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 62 · -2% | 96 · -8% | 146 · -20% | 168 · -15% | 28 · -5%* |
| H6 | 33 · -19% | 69 · -15% | 116 · -5% | 170 · -10% | 186 · -9% | 34 · -5% |
| D | 41 · -12% | 74 · -10% | 117 · -2% | 161 · -5% | 193 · -4% | 27 · -1%* |
| L | 43 · -20% | 78 · -12% | 110 · -1% | 156 · +3% | 182 · -1% | 35 · -28% |
| D+conf | 5 · +14%* | 11 · +4%* | 20 · +45%* | 28 · +31%* | 36 · +12% | 11 · -12%* |
| D+fade | 24 · -21%* | 37 · -18% | 51 · -7% | 61 · -10% | 62 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 64 · -7% | 99 · -6% | 152 · -11% | 173 · -6% | 23 · -25%* |
| H6 | 45 · +1% | 75 · -1% | 116 · -7% | 170 · -7% | 197 · -7% | 23 · -24%* |
| D | 44 · -0% | 76 · +3% | 119 · +3% | 172 · -4% | 204 · -4% | 16 · -28%* |
| L | 40 · -10% | 74 · -2% | 112 · -5% | 152 · +0% | 185 · -4% | 32 · -23% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 32 · +8% | 40 · +5% | 2 · -100%* |
| D+fade | 19 · +0%* | 29 · -2%* | 49 · -7% | 62 · -15% | 64 · -17% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 34 · -23% | 61 · -12% | 93 · -12% | 144 · -12% | 173 · -15% | 23 · +8%* |
| H6 | 43 · -35% | 80 · -12% | 110 · -13% | 173 · -9% | 193 · -9% | 27 · -1%* |
| D | 44 · -35% | 82 · -18% | 115 · -10% | 164 · -4% | 193 · -6% | 27 · -43%* |
| L | 53 · -33% | 82 · -17% | 113 · -6% | 159 · +1% | 185 · -4% | 31 · -15% |
| D+conf | 3 · +27%* | 15 · +36%* | 22 · +39%* | 34 · +23% | 42 · +23% | 7 · -62%* |
| D+fade | 31 · -34% | 47 · -24% | 58 · -34% | 73 · -32% | 74 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 102 · -7% | 153 · -12% | 169 · -13% | 27 · -37%* |
| H6 | 48 · -25% | 84 · -10% | 128 · -7% | 178 · -12% | 198 · -8% | 22 · -42%* |
| D | 44 · -5% | 78 · -10% | 124 · -2% | 180 · -6% | 196 · -5% | 24 · -25%* |
| L | 47 · +7% | 72 · -12% | 116 · -12% | 162 · -9% | 191 · -11% | 25 · +39%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 31 · -5% | 34 · +6% | 12 · -21%* |
| D+fade | 31 · -42% | 44 · -25% | 62 · -22% | 77 · -23% | 78 · -24% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 57 · -13% | 78 · -9% | 111 · -9% | 152 · -3% | 44 · -39% |
| H6 | 17 · -33%* | 60 · -27% | 96 · -19% | 127 · -7% | 170 · -9% | 50 · -4% |
| D | 17 · -32%* | 62 · -17% | 97 · -9% | 137 · -12% | 173 · -6% | 47 · -3% |
| L | 18 · -36%* | 64 · -11% | 96 · -5% | 139 · -12% | 170 · -7% | 47 · -23% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 18 · +17%* |
| D+fade | 11 · -31%* | 34 · -38% | 49 · -22% | 62 · -29% | 67 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 125. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.156 (n=96) | +0.009 (n=116) | -0.009 (n=117) | -0.045 (n=110) | -0.150 (n=20) | -0.098 (n=51) |
| spread · B | +0.040 (n=99) | -0.069 (n=116) | +0.000 (n=119) | +0.036 (n=112) | -0.167 (n=18) | +0.041 (n=49) |
| ml · A | -0.001 (n=93) | -0.003 (n=110) | -0.002 (n=115) | +0.000 (n=113) | +0.001 (n=22) | -0.003 (n=58) |
| ml · B | -0.005 (n=102) | -0.003 (n=128) | -0.002 (n=124) | -0.001 (n=116) | -0.005 (n=18) | -0.002 (n=62) |
| total · T | +1.051 (n=78) | +0.417 (n=96) | +0.134 (n=97) | +0.010 (n=96) | -0.143 (n=21) | +0.204 (n=49) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 196 | -0.281 (-0.78) | – | – | – |
| spread · A · D | 220 | -0.204 (-0.67) | – | – | – |
| spread · B · E | 196 | -0.344 (-1.06) | – | – | – |
| spread · B · D | 220 | -0.191 (-0.61) | – | – | – |
| ml · A · E | 196 | – | 0.2165 | 0.2064 | +0.0101 (2.09) |
| ml · A · D | 220 | – | 0.2129 | 0.2031 | +0.0098 (1.94) |
| ml · B · E | 196 | – | 0.2131 | 0.2064 | +0.0067 (1.17) |
| ml · B · D | 220 | – | 0.2092 | 0.2031 | +0.0060 (1.17) |
| total · T · E | 196 | +0.227 (0.61) | – | – | – |
| total · T · D | 220 | -0.103 (-0.30) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._