# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **218** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 27 · +6%* | 61 · +0% | 95 · -7% | 145 · -20% | 166 · -15% | 28 · -5%* |
| H6 | 32 · -17% | 68 · -13% | 114 · -3% | 168 · -9% | 184 · -8% | 34 · -5% |
| D | 40 · -10% | 73 · -9% | 116 · -1% | 160 · -5% | 191 · -4% | 27 · -1%* |
| L | 42 · -18% | 77 · -11% | 109 · -0% | 155 · +3% | 180 · -0% | 35 · -28% |
| D+conf | 5 · +14%* | 11 · +4%* | 20 · +45%* | 28 · +31%* | 36 · +12% | 11 · -12%* |
| D+fade | 23 · -18%* | 36 · -16% | 50 · -5% | 60 · -8% | 61 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 63 · -9% | 98 · -7% | 150 · -11% | 171 · -6% | 23 · -25%* |
| H6 | 45 · +1% | 75 · -1% | 115 · -6% | 169 · -6% | 196 · -7% | 22 · -30%* |
| D | 44 · -0% | 75 · +2% | 118 · +2% | 170 · -3% | 202 · -4% | 16 · -28%* |
| L | 40 · -10% | 73 · -4% | 111 · -6% | 150 · +0% | 183 · -4% | 32 · -23% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 32 · +8% | 40 · +5% | 2 · -100%* |
| D+fade | 19 · +0%* | 29 · -2%* | 49 · -7% | 61 · -13% | 63 · -16% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 33 · -21% | 60 · -10% | 92 · -11% | 143 · -12% | 172 · -14% | 22 · +4%* |
| H6 | 42 · -34% | 79 · -11% | 109 · -12% | 171 · -8% | 191 · -8% | 27 · -1%* |
| D | 43 · -33% | 81 · -17% | 114 · -9% | 163 · -3% | 191 · -5% | 27 · -43%* |
| L | 52 · -32% | 81 · -16% | 112 · -5% | 158 · +2% | 184 · -3% | 30 · -12% |
| D+conf | 3 · +27%* | 15 · +36%* | 22 · +39%* | 34 · +23% | 42 · +23% | 7 · -62%* |
| D+fade | 30 · -32% | 46 · -23% | 57 · -33% | 72 · -31% | 73 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 101 · -8% | 151 · -12% | 167 · -13% | 27 · -37%* |
| H6 | 48 · -25% | 84 · -10% | 127 · -6% | 176 · -13% | 196 · -8% | 22 · -42%* |
| D | 44 · -5% | 78 · -10% | 123 · -2% | 178 · -6% | 194 · -5% | 24 · -25%* |
| L | 47 · +7% | 72 · -12% | 114 · -12% | 160 · -9% | 189 · -11% | 25 · +39%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 30 · -8% | 33 · +3% | 12 · -21%* |
| D+fade | 31 · -42% | 44 · -25% | 61 · -20% | 76 · -22% | 77 · -23% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 57 · -13% | 78 · -9% | 110 · -10% | 151 · -4% | 43 · -38% |
| H6 | 17 · -33%* | 60 · -27% | 96 · -19% | 126 · -8% | 168 · -9% | 50 · -4% |
| D | 17 · -32%* | 62 · -17% | 96 · -10% | 135 · -12% | 171 · -6% | 47 · -3% |
| L | 18 · -36%* | 64 · -11% | 96 · -5% | 137 · -12% | 168 · -7% | 47 · -23% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 18 · +17%* |
| D+fade | 11 · -31%* | 34 · -38% | 48 · -24% | 60 · -30% | 65 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 125. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.168 (n=95) | -0.018 (n=114) | -0.009 (n=116) | -0.046 (n=109) | -0.150 (n=20) | -0.100 (n=50) |
| spread · B | +0.041 (n=98) | -0.070 (n=115) | +0.000 (n=118) | +0.036 (n=111) | -0.167 (n=18) | +0.041 (n=49) |
| ml · A | -0.001 (n=92) | -0.003 (n=109) | -0.002 (n=114) | +0.000 (n=112) | +0.001 (n=22) | -0.004 (n=57) |
| ml · B | -0.006 (n=101) | -0.003 (n=127) | -0.002 (n=123) | -0.001 (n=114) | -0.005 (n=18) | -0.002 (n=61) |
| total · T | +1.051 (n=78) | +0.417 (n=96) | +0.115 (n=96) | +0.010 (n=96) | -0.143 (n=21) | +0.167 (n=48) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 194 | -0.277 (-0.76) | – | – | – |
| spread · A · D | 218 | -0.203 (-0.65) | – | – | – |
| spread · B · E | 194 | -0.360 (-1.10) | – | – | – |
| spread · B · D | 218 | -0.207 (-0.65) | – | – | – |
| ml · A · E | 194 | – | 0.2156 | 0.2063 | +0.0093 (1.95) |
| ml · A · D | 218 | – | 0.2121 | 0.2032 | +0.0089 (1.77) |
| ml · B · E | 194 | – | 0.2133 | 0.2063 | +0.0071 (1.22) |
| ml · B · D | 218 | – | 0.2094 | 0.2032 | +0.0061 (1.18) |
| total · T · E | 194 | +0.202 (0.54) | – | – | – |
| total · T · D | 218 | -0.146 (-0.42) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._