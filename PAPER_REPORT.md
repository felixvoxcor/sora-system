# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **259** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 32 · +1% | 72 · -2% | 114 · -6% | 170 · -17% | 198 · -13% | 32 · -11% |
| H6 | 38 · -10% | 77 · -11% | 136 · -3% | 200 · -8% | 222 · -7% | 37 · -2% |
| D | 46 · -5% | 84 · -7% | 135 · -3% | 189 · -4% | 229 · -3% | 30 · +2% |
| L | 50 · -20% | 89 · -10% | 127 · +0% | 185 · +2% | 218 · -0% | 38 · -29% |
| D+conf | 6 · +26%* | 13 · +17%* | 25 · +38%* | 38 · +31% | 50 · +15% | 12 · -4%* |
| D+fade | 26 · -12%* | 41 · -12% | 57 · -7% | 70 · -8% | 71 · -9% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 45 · -24% | 75 · -11% | 119 · -4% | 179 · -11% | 205 · -8% | 25 · -31%* |
| H6 | 57 · -0% | 93 · -4% | 140 · -8% | 202 · -9% | 232 · -8% | 27 · -36%* |
| D | 52 · +2% | 91 · -2% | 139 · -3% | 202 · -8% | 241 · -7% | 18 · -36%* |
| L | 46 · -9% | 84 · -1% | 130 · -10% | 176 · -5% | 217 · -8% | 39 · -27% |
| D+conf | 6 · -5%* | 14 · -5%* | 22 · +4%* | 39 · -2% | 50 · -1% | 2 · -100%* |
| D+fade | 22 · +3%* | 35 · -3% | 56 · -9% | 72 · -16% | 76 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 38 · -25% | 72 · -10% | 109 · -10% | 167 · -11% | 201 · -14% | 29 · +0%* |
| H6 | 49 · -26% | 90 · -10% | 129 · -12% | 203 · -4% | 227 · -3% | 32 · +1% |
| D | 49 · -27% | 91 · -16% | 134 · -10% | 194 · -3% | 229 · -2% | 30 · -31% |
| L | 59 · -28% | 91 · -16% | 130 · -8% | 188 · +1% | 221 · -2% | 34 · -10% |
| D+conf | 4 · -5%* | 17 · +20%* | 27 · +33%* | 42 · +23% | 53 · +21% | 8 · -67%* |
| D+fade | 34 · -30% | 51 · -23% | 64 · -33% | 84 · -30% | 86 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 46 · -12% | 78 · -14% | 122 · -11% | 180 · -13% | 200 · -13% | 30 · -23% |
| H6 | 59 · -19% | 102 · -12% | 152 · -7% | 211 · -11% | 233 · -6% | 26 · -24%* |
| D | 53 · +1% | 90 · -6% | 146 · -1% | 211 · -5% | 230 · -6% | 29 · -19%* |
| L | 52 · +13% | 82 · -9% | 132 · -9% | 190 · -9% | 223 · -11% | 32 · +33% |
| D+conf | 3 · +92%* | 8 · +10%* | 21 · -16%* | 37 · -11% | 41 · -3% | 16 · -6%* |
| D+fade | 35 · -29% | 50 · -18% | 72 · -15% | 89 · -16% | 91 · -18% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 63 · -15% | 86 · -9% | 130 · -3% | 180 · +2% | 50 · -35% |
| H6 | 21 · -28%* | 67 · -29% | 106 · -17% | 144 · -6% | 199 · -8% | 60 · -1% |
| D | 21 · -36%* | 71 · -19% | 111 · -10% | 157 · -12% | 204 · -6% | 55 · +7% |
| L | 22 · -48%* | 74 · -15% | 112 · -8% | 161 · -12% | 203 · -7% | 53 · -17% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 34 · +18% | 45 · +27% | 22 · +30%* |
| D+fade | 14 · -32%* | 39 · -31% | 57 · -16% | 72 · -23% | 79 · -18% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 128. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.219 (n=114) | +0.044 (n=136) | -0.015 (n=135) | -0.039 (n=127) | -0.040 (n=25) | -0.105 (n=57) |
| spread · B | +0.034 (n=119) | -0.014 (n=140) | -0.029 (n=139) | +0.031 (n=130) | -0.182 (n=22) | +0.036 (n=56) |
| ml · A | +0.000 (n=109) | -0.002 (n=129) | -0.001 (n=134) | -0.000 (n=130) | +0.002 (n=27) | -0.004 (n=64) |
| ml · B | -0.005 (n=122) | -0.002 (n=152) | -0.003 (n=146) | -0.001 (n=132) | -0.005 (n=21) | -0.001 (n=72) |
| total · T | +0.965 (n=86) | +0.368 (n=106) | +0.126 (n=111) | +0.009 (n=112) | -0.143 (n=21) | +0.246 (n=57) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 230 | -0.139 (-0.42) | – | – | – |
| spread · A · D | 259 | -0.035 (-0.12) | – | – | – |
| spread · B · E | 230 | -0.272 (-0.93) | – | – | – |
| spread · B · D | 259 | -0.189 (-0.67) | – | – | – |
| ml · A · E | 230 | – | 0.2181 | 0.2088 | +0.0093 (2.12) |
| ml · A · D | 259 | – | 0.2170 | 0.2090 | +0.0080 (1.68) |
| ml · B · E | 230 | – | 0.2171 | 0.2088 | +0.0083 (1.58) |
| ml · B · D | 259 | – | 0.2167 | 0.2090 | +0.0077 (1.61) |
| total · T · E | 230 | +0.241 (0.70) | – | – | – |
| total · T · D | 259 | -0.218 (-0.70) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._