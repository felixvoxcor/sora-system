# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **233** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 65 · -0% | 103 · -7% | 155 · -19% | 178 · -13% | 29 · -1%* |
| H6 | 33 · -19% | 70 · -16% | 124 · -3% | 183 · -7% | 199 · -6% | 34 · -5% |
| D | 41 · -12% | 77 · -11% | 123 · -2% | 173 · -4% | 206 · -3% | 27 · -1%* |
| L | 45 · -24% | 81 · -13% | 115 · -1% | 166 · +3% | 194 · +1% | 36 · -30% |
| D+conf | 5 · +14%* | 11 · +4%* | 22 · +40%* | 34 · +30% | 43 · +16% | 11 · -12%* |
| D+fade | 24 · -21%* | 39 · -18% | 53 · -7% | 64 · -8% | 65 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -20% | 65 · -9% | 104 · -3% | 161 · -11% | 184 · -7% | 23 · -25%* |
| H6 | 47 · +1% | 79 · -1% | 123 · -6% | 180 · -7% | 209 · -7% | 24 · -27%* |
| D | 45 · +2% | 80 · +2% | 124 · +1% | 181 · -4% | 217 · -4% | 16 · -28%* |
| L | 41 · -7% | 76 · -0% | 118 · -7% | 161 · -2% | 196 · -5% | 34 · -22% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 34 · +7% | 45 · +6% | 2 · -100%* |
| D+fade | 20 · +5%* | 32 · +1% | 53 · -7% | 66 · -14% | 69 · -18% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 35 · -18% | 65 · -9% | 99 · -7% | 152 · -10% | 183 · -12% | 24 · +4%* |
| H6 | 44 · -33% | 82 · -12% | 116 · -11% | 184 · -4% | 206 · -5% | 27 · -1%* |
| D | 44 · -35% | 84 · -18% | 121 · -10% | 175 · -4% | 205 · -4% | 28 · -45%* |
| L | 54 · -34% | 84 · -19% | 117 · -7% | 168 · +2% | 196 · -3% | 33 · -17% |
| D+conf | 3 · +27%* | 15 · +36%* | 24 · +42%* | 39 · +28% | 48 · +29% | 8 · -67%* |
| D+fade | 31 · -34% | 48 · -26% | 60 · -37% | 77 · -33% | 78 · -34% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 41 · -9% | 68 · -17% | 107 · -10% | 162 · -13% | 179 · -14% | 28 · -30%* |
| H6 | 49 · -27% | 87 · -13% | 135 · -8% | 189 · -12% | 209 · -7% | 24 · -31%* |
| D | 45 · -8% | 80 · -12% | 130 · -4% | 190 · -8% | 207 · -7% | 26 · -16%* |
| L | 48 · +4% | 73 · -13% | 120 · -15% | 172 · -12% | 202 · -14% | 27 · +43%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 33 · -6% | 37 · +2% | 14 · -4%* |
| D+fade | 32 · -44% | 46 · -28% | 66 · -26% | 82 · -28% | 83 · -28% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 59 · -16% | 80 · -12% | 119 · -7% | 162 · -2% | 45 · -36% |
| H6 | 20 · -33%* | 64 · -29% | 101 · -19% | 134 · -8% | 180 · -10% | 53 · -3% |
| D | 19 · -40%* | 66 · -19% | 103 · -11% | 145 · -13% | 184 · -8% | 49 · +1% |
| L | 20 · -42%* | 68 · -13% | 103 · -8% | 148 · -14% | 181 · -8% | 49 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 42 · +23% | 19 · +20%* |
| D+fade | 12 · -37%* | 36 · -36% | 53 · -21% | 66 · -28% | 71 · -22% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.214 (n=103) | +0.056 (n=124) | +0.008 (n=123) | -0.043 (n=115) | -0.045 (n=22) | -0.113 (n=53) |
| spread · B | +0.048 (n=104) | -0.033 (n=123) | -0.016 (n=124) | +0.034 (n=118) | -0.167 (n=18) | +0.038 (n=53) |
| ml · A | +0.000 (n=99) | -0.002 (n=116) | -0.001 (n=121) | +0.000 (n=117) | +0.003 (n=24) | -0.004 (n=60) |
| ml · B | -0.005 (n=107) | -0.003 (n=135) | -0.003 (n=130) | -0.001 (n=120) | -0.005 (n=18) | -0.001 (n=66) |
| total · T | +0.988 (n=80) | +0.356 (n=101) | +0.097 (n=103) | +0.000 (n=103) | -0.143 (n=21) | +0.170 (n=53) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 207 | -0.185 (-0.52) | – | – | – |
| spread · A · D | 233 | -0.219 (-0.73) | – | – | – |
| spread · B · E | 207 | -0.312 (-0.99) | – | – | – |
| spread · B · D | 233 | -0.238 (-0.79) | – | – | – |
| ml · A · E | 207 | – | 0.2160 | 0.2075 | +0.0085 (1.82) |
| ml · A · D | 233 | – | 0.2142 | 0.2050 | +0.0092 (1.88) |
| ml · B · E | 207 | – | 0.2151 | 0.2075 | +0.0076 (1.38) |
| ml · B · D | 233 | – | 0.2129 | 0.2050 | +0.0078 (1.57) |
| total · T · E | 207 | +0.170 (0.48) | – | – | – |
| total · T · D | 233 | -0.243 (-0.74) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._