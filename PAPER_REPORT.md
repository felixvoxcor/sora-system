# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **237** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 29 · -2%* | 67 · -3% | 106 · -10% | 158 · -20% | 182 · -15% | 29 · -1%* |
| H6 | 33 · -19% | 71 · -17% | 126 · -5% | 186 · -9% | 203 · -8% | 34 · -5% |
| D | 41 · -12% | 78 · -12% | 125 · -4% | 175 · -5% | 209 · -4% | 28 · +2%* |
| L | 46 · -25% | 82 · -14% | 117 · -2% | 169 · +1% | 197 · -0% | 37 · -27% |
| D+conf | 5 · +14%* | 11 · +4%* | 23 · +34%* | 35 · +26% | 45 · +11% | 11 · -12%* |
| D+fade | 24 · -21%* | 39 · -18% | 53 · -7% | 64 · -8% | 65 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -22% | 67 · -12% | 107 · -5% | 165 · -13% | 188 · -9% | 23 · -25%* |
| H6 | 48 · -1% | 81 · -4% | 125 · -7% | 184 · -9% | 213 · -9% | 24 · -27%* |
| D | 45 · +2% | 82 · -0% | 127 · -1% | 185 · -6% | 221 · -6% | 16 · -28%* |
| L | 41 · -7% | 76 · -0% | 120 · -8% | 163 · -3% | 199 · -6% | 35 · -24% |
| D+conf | 5 · -23%* | 12 · -5%* | 20 · +5%* | 37 · -2% | 48 · -0% | 2 · -100%* |
| D+fade | 20 · +5%* | 32 · +1% | 53 · -7% | 66 · -14% | 69 · -18% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · -21% | 67 · -12% | 102 · -10% | 155 · -11% | 186 · -14% | 25 · +7%* |
| H6 | 44 · -33% | 84 · -14% | 118 · -13% | 187 · -6% | 209 · -6% | 28 · -5%* |
| D | 44 · -35% | 86 · -19% | 123 · -11% | 177 · -5% | 209 · -5% | 28 · -45%* |
| L | 55 · -35% | 85 · -20% | 119 · -9% | 171 · +0% | 200 · -4% | 33 · -17% |
| D+conf | 3 · +27%* | 16 · +28%* | 25 · +36%* | 40 · +25% | 50 · +24% | 8 · -67%* |
| D+fade | 31 · -34% | 48 · -26% | 60 · -37% | 77 · -33% | 79 · -32% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 42 · -11% | 69 · -19% | 110 · -12% | 165 · -15% | 182 · -16% | 29 · -32%* |
| H6 | 50 · -28% | 89 · -15% | 137 · -9% | 193 · -14% | 213 · -9% | 24 · -31%* |
| D | 46 · -10% | 81 · -13% | 133 · -6% | 194 · -10% | 211 · -9% | 26 · -16%* |
| L | 48 · +4% | 73 · -13% | 121 · -16% | 176 · -14% | 206 · -16% | 27 · +43%* |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 14 · -4%* |
| D+fade | 32 · -44% | 46 · -28% | 66 · -26% | 82 · -28% | 83 · -28% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 60 · -14% | 81 · -10% | 120 · -6% | 165 · -2% | 46 · -33% |
| H6 | 21 · -28%* | 66 · -28% | 103 · -19% | 136 · -8% | 183 · -10% | 54 · -4% |
| D | 20 · -33%* | 68 · -18% | 105 · -11% | 147 · -13% | 188 · -8% | 49 · +1% |
| L | 20 · -42%* | 70 · -13% | 106 · -7% | 151 · -13% | 185 · -8% | 49 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 42 · +23% | 19 · +20%* |
| D+fade | 13 · -27%* | 37 · -33% | 54 · -19% | 67 · -26% | 72 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.217 (n=106) | +0.040 (n=126) | -0.008 (n=125) | -0.043 (n=117) | -0.043 (n=23) | -0.113 (n=53) |
| spread · B | +0.056 (n=107) | -0.040 (n=125) | -0.039 (n=127) | +0.033 (n=120) | -0.200 (n=20) | +0.038 (n=53) |
| ml · A | +0.001 (n=102) | -0.003 (n=118) | -0.001 (n=123) | +0.000 (n=119) | +0.003 (n=25) | -0.004 (n=60) |
| ml · B | -0.005 (n=110) | -0.003 (n=137) | -0.003 (n=133) | -0.001 (n=121) | -0.004 (n=20) | -0.001 (n=66) |
| total · T | +1.012 (n=81) | +0.388 (n=103) | +0.133 (n=105) | +0.009 (n=106) | -0.143 (n=21) | +0.241 (n=54) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 211 | -0.239 (-0.68) | – | – | – |
| spread · A · D | 237 | -0.234 (-0.78) | – | – | – |
| spread · B · E | 211 | -0.365 (-1.16) | – | – | – |
| spread · B · D | 237 | -0.292 (-0.97) | – | – | – |
| ml · A · E | 211 | – | 0.2172 | 0.2075 | +0.0097 (2.08) |
| ml · A · D | 237 | – | 0.2153 | 0.2054 | +0.0099 (2.05) |
| ml · B · E | 211 | – | 0.2163 | 0.2075 | +0.0088 (1.61) |
| ml · B · D | 237 | – | 0.2146 | 0.2054 | +0.0092 (1.84) |
| total · T · E | 211 | +0.196 (0.56) | – | – | – |
| total · T · D | 237 | -0.228 (-0.71) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._