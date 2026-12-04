# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **256** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 31 · -2% | 71 · -3% | 112 · -8% | 168 · -18% | 196 · -14% | 31 · -8% |
| H6 | 37 · -13% | 76 · -13% | 134 · -5% | 197 · -8% | 219 · -8% | 37 · -2% |
| D | 45 · -7% | 83 · -8% | 133 · -4% | 186 · -5% | 226 · -4% | 30 · +2% |
| L | 49 · -22% | 88 · -11% | 125 · -1% | 182 · +2% | 215 · -1% | 38 · -29% |
| D+conf | 5 · +14%* | 12 · +12%* | 24 · +36%* | 37 · +30% | 49 · +14% | 12 · -4%* |
| D+fade | 26 · -12%* | 41 · -12% | 57 · -7% | 69 · -6% | 70 · -8% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -29% | 73 · -14% | 116 · -5% | 176 · -12% | 202 · -8% | 25 · -31%* |
| H6 | 55 · -4% | 90 · -5% | 137 · -8% | 199 · -9% | 229 · -8% | 27 · -36%* |
| D | 50 · -1% | 88 · -3% | 136 · -3% | 199 · -8% | 238 · -7% | 18 · -36%* |
| L | 45 · -11% | 81 · -2% | 127 · -10% | 173 · -6% | 214 · -8% | 39 · -27% |
| D+conf | 5 · -23%* | 13 · -12%* | 21 · -0%* | 38 · -4% | 49 · -2% | 2 · -100%* |
| D+fade | 22 · +3%* | 34 · +0% | 55 · -7% | 71 · -15% | 75 · -17% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -25% | 70 · -11% | 107 · -11% | 165 · -11% | 199 · -14% | 28 · -1%* |
| H6 | 49 · -26% | 89 · -12% | 127 · -13% | 200 · -5% | 224 · -3% | 32 · +1% |
| D | 49 · -27% | 91 · -16% | 132 · -10% | 191 · -3% | 226 · -2% | 30 · -31% |
| L | 59 · -28% | 91 · -16% | 128 · -8% | 185 · +1% | 218 · -2% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 26 · +31%* | 41 · +22% | 52 · +19% | 8 · -67%* |
| D+fade | 34 · -30% | 51 · -23% | 64 · -33% | 83 · -30% | 85 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 44 · -12% | 75 · -15% | 119 · -12% | 177 · -13% | 197 · -13% | 30 · -23% |
| H6 | 57 · -20% | 99 · -13% | 149 · -8% | 208 · -11% | 230 · -7% | 26 · -24%* |
| D | 51 · +1% | 87 · -6% | 143 · -1% | 208 · -6% | 227 · -6% | 29 · -19%* |
| L | 51 · +11% | 79 · -9% | 129 · -9% | 187 · -9% | 220 · -11% | 32 · +33% |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 16 · -6%* |
| D+fade | 35 · -29% | 49 · -19% | 71 · -15% | 88 · -16% | 90 · -18% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 62 · -14% | 84 · -9% | 128 · -3% | 177 · +2% | 50 · -35% |
| H6 | 21 · -28%* | 66 · -28% | 105 · -17% | 142 · -6% | 196 · -8% | 60 · -1% |
| D | 20 · -33%* | 70 · -18% | 110 · -10% | 154 · -12% | 201 · -6% | 55 · +7% |
| L | 21 · -45%* | 73 · -14% | 111 · -7% | 158 · -12% | 200 · -7% | 53 · -17% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 44 · +26% | 22 · +30%* |
| D+fade | 13 · -27%* | 38 · -29% | 56 · -15% | 70 · -21% | 77 · -16% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.214 (n=112) | +0.045 (n=134) | -0.015 (n=133) | -0.040 (n=125) | -0.042 (n=24) | -0.105 (n=57) |
| spread · B | +0.034 (n=116) | -0.015 (n=137) | -0.029 (n=136) | +0.031 (n=127) | -0.190 (n=21) | +0.036 (n=55) |
| ml · A | -0.000 (n=107) | -0.002 (n=127) | -0.001 (n=132) | +0.000 (n=128) | +0.003 (n=26) | -0.004 (n=64) |
| ml · B | -0.005 (n=119) | -0.002 (n=149) | -0.003 (n=143) | -0.001 (n=129) | -0.004 (n=20) | -0.002 (n=71) |
| total · T | +0.988 (n=84) | +0.381 (n=105) | +0.127 (n=110) | +0.009 (n=111) | -0.143 (n=21) | +0.250 (n=56) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 227 | -0.175 (-0.52) | – | – | – |
| spread · A · D | 256 | -0.050 (-0.18) | – | – | – |
| spread · B · E | 227 | -0.325 (-1.09) | – | – | – |
| spread · B · D | 256 | -0.217 (-0.75) | – | – | – |
| ml · A · E | 227 | – | 0.2196 | 0.2098 | +0.0097 (2.19) |
| ml · A · D | 256 | – | 0.2182 | 0.2100 | +0.0082 (1.72) |
| ml · B · E | 227 | – | 0.2187 | 0.2098 | +0.0089 (1.70) |
| ml · B · D | 256 | – | 0.2180 | 0.2100 | +0.0080 (1.67) |
| total · T · E | 227 | +0.236 (0.68) | – | – | – |
| total · T · D | 256 | -0.210 (-0.67) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._