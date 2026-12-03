# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **245** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 29 · -2%* | 68 · -2% | 107 · -9% | 161 · -19% | 187 · -15% | 30 · -5% |
| H6 | 35 · -13% | 73 · -14% | 130 · -5% | 190 · -9% | 208 · -8% | 37 · -2% |
| D | 43 · -7% | 80 · -10% | 129 · -4% | 179 · -5% | 215 · -4% | 30 · +2% |
| L | 47 · -23% | 84 · -11% | 121 · -1% | 174 · +2% | 204 · -0% | 38 · -29% |
| D+conf | 5 · +14%* | 11 · +4%* | 23 · +34%* | 35 · +26% | 45 · +11% | 12 · -4%* |
| D+fade | 25 · -17%* | 40 · -15% | 56 · -9% | 67 · -9% | 68 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -24% | 68 · -13% | 108 · -6% | 168 · -14% | 192 · -10% | 25 · -31%* |
| H6 | 51 · -4% | 84 · -5% | 129 · -9% | 190 · -9% | 220 · -8% | 25 · -30%* |
| D | 47 · +1% | 84 · -0% | 130 · -0% | 191 · -6% | 227 · -6% | 18 · -36%* |
| L | 42 · -9% | 78 · -0% | 122 · -8% | 166 · -3% | 205 · -6% | 37 · -28% |
| D+conf | 5 · -23%* | 12 · -5%* | 20 · +5%* | 37 · -2% | 48 · -0% | 2 · -100%* |
| D+fade | 21 · -0%* | 33 · -2% | 54 · -9% | 68 · -17% | 71 · -20% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · -21% | 68 · -8% | 103 · -7% | 157 · -10% | 191 · -13% | 26 · +2%* |
| H6 | 46 · -21% | 86 · -9% | 122 · -9% | 192 · -3% | 215 · -4% | 30 · -1% |
| D | 46 · -22% | 88 · -13% | 126 · -7% | 182 · -2% | 215 · -3% | 30 · -31% |
| L | 57 · -25% | 87 · -14% | 122 · -4% | 176 · +4% | 207 · -1% | 34 · -10% |
| D+conf | 3 · +27%* | 16 · +28%* | 25 · +36%* | 40 · +25% | 51 · +22% | 8 · -67%* |
| D+fade | 32 · -25% | 49 · -20% | 62 · -31% | 80 · -29% | 82 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -10% | 70 · -18% | 112 · -13% | 167 · -15% | 187 · -15% | 30 · -23% |
| H6 | 53 · -24% | 93 · -14% | 142 · -8% | 199 · -11% | 220 · -6% | 25 · -21%* |
| D | 48 · -3% | 83 · -9% | 137 · -3% | 200 · -7% | 217 · -6% | 28 · -16%* |
| L | 49 · +5% | 74 · -12% | 124 · -11% | 181 · -11% | 211 · -13% | 30 · +37% |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 16 · -6%* |
| D+fade | 33 · -41% | 47 · -27% | 68 · -21% | 85 · -21% | 86 · -22% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 61 · -12% | 82 · -9% | 123 · -5% | 170 · -0% | 47 · -31% |
| H6 | 21 · -28%* | 66 · -28% | 104 · -18% | 137 · -7% | 189 · -9% | 56 · -1% |
| D | 20 · -33%* | 68 · -18% | 106 · -10% | 148 · -12% | 193 · -6% | 52 · +6% |
| L | 20 · -42%* | 70 · -13% | 106 · -7% | 153 · -11% | 192 · -6% | 50 · -24% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 43 · +25% | 21 · +27%* |
| D+fade | 13 · -27%* | 37 · -33% | 54 · -19% | 67 · -26% | 73 · -19% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.215 (n=107) | +0.062 (n=130) | +0.008 (n=129) | -0.041 (n=121) | -0.043 (n=23) | -0.071 (n=56) |
| spread · B | +0.037 (n=108) | -0.008 (n=129) | -0.031 (n=130) | +0.033 (n=122) | -0.200 (n=20) | +0.037 (n=54) |
| ml · A | +0.000 (n=103) | -0.002 (n=122) | -0.001 (n=126) | +0.000 (n=122) | +0.003 (n=25) | -0.004 (n=62) |
| ml · B | -0.005 (n=112) | -0.002 (n=142) | -0.003 (n=137) | -0.001 (n=124) | -0.004 (n=20) | -0.001 (n=68) |
| total · T | +1.012 (n=82) | +0.385 (n=104) | +0.132 (n=106) | +0.009 (n=106) | -0.143 (n=21) | +0.241 (n=54) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 217 | -0.194 (-0.56) | – | – | – |
| spread · A · D | 245 | -0.067 (-0.23) | – | – | – |
| spread · B · E | 217 | -0.366 (-1.18) | – | – | – |
| spread · B · D | 245 | -0.218 (-0.74) | – | – | – |
| ml · A · E | 217 | – | 0.2198 | 0.2107 | +0.0091 (1.99) |
| ml · A · D | 245 | – | 0.2171 | 0.2096 | +0.0075 (1.53) |
| ml · B · E | 217 | – | 0.2193 | 0.2107 | +0.0086 (1.61) |
| ml · B · D | 245 | – | 0.2174 | 0.2096 | +0.0077 (1.57) |
| total · T · E | 217 | +0.231 (0.66) | – | – | – |
| total · T · D | 245 | -0.176 (-0.55) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._