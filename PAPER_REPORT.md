# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **225** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 63 · -0% | 99 · -7% | 149 · -19% | 172 · -13% | 29 · -1%* |
| H6 | 33 · -19% | 70 · -16% | 118 · -5% | 175 · -10% | 191 · -8% | 34 · -5% |
| D | 41 · -12% | 75 · -11% | 119 · -2% | 166 · -5% | 198 · -4% | 27 · -1%* |
| L | 44 · -22% | 79 · -13% | 113 · -1% | 161 · +3% | 187 · -0% | 35 · -28% |
| D+conf | 5 · +14%* | 11 · +4%* | 21 · +47%* | 30 · +35% | 38 · +17% | 11 · -12%* |
| D+fade | 24 · -21%* | 38 · -20% | 52 · -9% | 63 · -10% | 64 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 64 · -7% | 100 · -5% | 156 · -12% | 178 · -7% | 23 · -25%* |
| H6 | 45 · +1% | 76 · -3% | 118 · -8% | 173 · -9% | 201 · -8% | 24 · -27%* |
| D | 44 · -0% | 77 · +1% | 121 · +1% | 176 · -6% | 209 · -5% | 16 · -28%* |
| L | 40 · -10% | 74 · -2% | 115 · -8% | 156 · -2% | 189 · -6% | 33 · -20% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 33 · +5% | 42 · +5% | 2 · -100%* |
| D+fade | 19 · +0%* | 30 · -5% | 51 · -11% | 64 · -17% | 66 · -20% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -18% | 63 · -11% | 96 · -9% | 147 · -11% | 177 · -13% | 24 · +4%* |
| H6 | 43 · -35% | 81 · -13% | 112 · -13% | 176 · -8% | 198 · -8% | 27 · -1%* |
| D | 44 · -35% | 83 · -19% | 117 · -9% | 168 · -4% | 198 · -5% | 27 · -43%* |
| L | 54 · -34% | 83 · -18% | 115 · -6% | 164 · +2% | 190 · -3% | 31 · -15% |
| D+conf | 3 · +27%* | 15 · +36%* | 23 · +42%* | 35 · +26% | 44 · +28% | 7 · -62%* |
| D+fade | 31 · -34% | 48 · -26% | 59 · -36% | 76 · -32% | 77 · -33% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 102 · -7% | 156 · -12% | 173 · -13% | 28 · -30%* |
| H6 | 48 · -25% | 85 · -11% | 129 · -8% | 182 · -13% | 202 · -8% | 23 · -33%* |
| D | 44 · -5% | 79 · -11% | 126 · -4% | 184 · -8% | 200 · -7% | 25 · -18%* |
| L | 47 · +7% | 72 · -12% | 118 · -13% | 166 · -11% | 195 · -13% | 26 · +33%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 32 · -8% | 35 · +3% | 13 · -6%* |
| D+fade | 31 · -42% | 45 · -27% | 64 · -24% | 79 · -25% | 80 · -26% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 59 · -16% | 80 · -12% | 114 · -10% | 157 · -4% | 44 · -39% |
| H6 | 19 · -30%* | 63 · -28% | 99 · -19% | 130 · -8% | 174 · -10% | 51 · -6% |
| D | 18 · -36%* | 65 · -18% | 100 · -10% | 140 · -13% | 178 · -8% | 47 · -3% |
| L | 19 · -39%* | 67 · -12% | 99 · -6% | 142 · -13% | 174 · -8% | 48 · -25% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 18 · +17%* |
| D+fade | 12 · -37%* | 36 · -36% | 51 · -21% | 64 · -28% | 69 · -23% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.152 (n=99) | +0.000 (n=118) | -0.017 (n=119) | -0.044 (n=113) | -0.143 (n=21) | -0.115 (n=52) |
| spread · B | +0.060 (n=100) | -0.068 (n=118) | +0.000 (n=121) | +0.035 (n=115) | -0.167 (n=18) | +0.039 (n=51) |
| ml · A | -0.001 (n=96) | -0.003 (n=112) | -0.002 (n=117) | +0.000 (n=115) | +0.001 (n=23) | -0.004 (n=59) |
| ml · B | -0.005 (n=102) | -0.003 (n=129) | -0.002 (n=126) | -0.001 (n=118) | -0.005 (n=18) | -0.001 (n=64) |
| total · T | +0.988 (n=80) | +0.394 (n=99) | +0.130 (n=100) | +0.000 (n=99) | -0.143 (n=21) | +0.176 (n=51) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 201 | -0.221 (-0.61) | – | – | – |
| spread · A · D | 225 | -0.206 (-0.67) | – | – | – |
| spread · B · E | 201 | -0.327 (-1.01) | – | – | – |
| spread · B · D | 225 | -0.240 (-0.77) | – | – | – |
| ml · A · E | 201 | – | 0.2196 | 0.2102 | +0.0094 (1.96) |
| ml · A · D | 225 | – | 0.2157 | 0.2060 | +0.0097 (1.95) |
| ml · B · E | 201 | – | 0.2171 | 0.2102 | +0.0069 (1.22) |
| ml · B · D | 225 | – | 0.2132 | 0.2060 | +0.0072 (1.41) |
| total · T · E | 201 | +0.142 (0.39) | – | – | – |
| total · T · D | 225 | -0.188 (-0.56) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._