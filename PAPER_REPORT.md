# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **222** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 28 · +2%* | 62 · -2% | 97 · -7% | 147 · -19% | 169 · -14% | 29 · -1%* |
| H6 | 33 · -19% | 69 · -15% | 116 · -5% | 172 · -9% | 188 · -8% | 34 · -5% |
| D | 41 · -12% | 74 · -10% | 117 · -2% | 163 · -4% | 195 · -3% | 27 · -1%* |
| L | 43 · -20% | 78 · -12% | 111 · -0% | 158 · +4% | 184 · +0% | 35 · -28% |
| D+conf | 5 · +14%* | 11 · +4%* | 20 · +45%* | 29 · +33%* | 37 · +14% | 11 · -12%* |
| D+fade | 24 · -21%* | 37 · -18% | 51 · -7% | 62 · -8% | 63 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -17% | 64 · -7% | 99 · -6% | 154 · -12% | 175 · -7% | 23 · -25%* |
| H6 | 45 · +1% | 75 · -1% | 117 · -7% | 172 · -8% | 199 · -8% | 23 · -24%* |
| D | 44 · -0% | 76 · +3% | 120 · +2% | 174 · -5% | 206 · -5% | 16 · -28%* |
| L | 40 · -10% | 74 · -2% | 113 · -6% | 153 · -1% | 186 · -5% | 33 · -20% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 33 · +5% | 41 · +3% | 2 · -100%* |
| D+fade | 19 · +0%* | 29 · -2%* | 50 · -9% | 63 · -16% | 65 · -18% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 34 · -23% | 61 · -12% | 94 · -9% | 145 · -11% | 175 · -13% | 23 · +8%* |
| H6 | 43 · -35% | 80 · -12% | 110 · -13% | 174 · -8% | 195 · -7% | 27 · -1%* |
| D | 44 · -35% | 82 · -18% | 115 · -10% | 165 · -4% | 195 · -4% | 27 · -43%* |
| L | 53 · -33% | 82 · -17% | 113 · -6% | 161 · +3% | 187 · -2% | 31 · -15% |
| D+conf | 3 · +27%* | 15 · +36%* | 22 · +39%* | 34 · +23% | 43 · +26% | 7 · -62%* |
| D+fade | 31 · -34% | 47 · -24% | 58 · -34% | 74 · -30% | 75 · -31% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -7% | 67 · -16% | 102 · -7% | 154 · -12% | 171 · -14% | 27 · -37%* |
| H6 | 48 · -25% | 84 · -10% | 128 · -7% | 180 · -13% | 200 · -9% | 22 · -42%* |
| D | 44 · -5% | 78 · -10% | 125 · -3% | 182 · -7% | 198 · -6% | 24 · -25%* |
| L | 47 · +7% | 72 · -12% | 117 · -13% | 163 · -10% | 192 · -12% | 26 · +33%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 32 · -8% | 35 · +3% | 12 · -21%* |
| D+fade | 31 · -42% | 44 · -25% | 63 · -23% | 78 · -24% | 79 · -25% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 58 · -14% | 79 · -11% | 112 · -10% | 154 · -3% | 44 · -39% |
| H6 | 18 · -37%* | 61 · -28% | 97 · -20% | 128 · -8% | 171 · -10% | 51 · -6% |
| D | 18 · -36%* | 63 · -18% | 98 · -10% | 138 · -13% | 175 · -7% | 47 · -3% |
| L | 19 · -39%* | 65 · -12% | 97 · -6% | 140 · -13% | 172 · -8% | 47 · -23% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 18 · +17%* |
| D+fade | 12 · -37%* | 35 · -40% | 50 · -24% | 63 · -30% | 68 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 125. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.165 (n=97) | +0.009 (n=116) | -0.009 (n=117) | -0.045 (n=111) | -0.150 (n=20) | -0.098 (n=51) |
| spread · B | +0.040 (n=99) | -0.068 (n=117) | +0.000 (n=120) | +0.035 (n=113) | -0.167 (n=18) | +0.040 (n=50) |
| ml · A | -0.001 (n=94) | -0.003 (n=110) | -0.002 (n=115) | +0.000 (n=113) | +0.001 (n=22) | -0.003 (n=58) |
| ml · B | -0.005 (n=102) | -0.003 (n=128) | -0.002 (n=125) | -0.001 (n=117) | -0.005 (n=18) | -0.001 (n=63) |
| total · T | +0.987 (n=79) | +0.392 (n=97) | +0.122 (n=98) | +0.000 (n=97) | -0.143 (n=21) | +0.180 (n=50) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 198 | -0.276 (-0.77) | – | – | – |
| spread · A · D | 222 | -0.205 (-0.67) | – | – | – |
| spread · B · E | 198 | -0.376 (-1.17) | – | – | – |
| spread · B · D | 222 | -0.226 (-0.72) | – | – | – |
| ml · A · E | 198 | – | 0.2167 | 0.2072 | +0.0095 (1.99) |
| ml · A · D | 222 | – | 0.2131 | 0.2037 | +0.0094 (1.88) |
| ml · B · E | 198 | – | 0.2142 | 0.2072 | +0.0070 (1.23) |
| ml · B · D | 222 | – | 0.2102 | 0.2037 | +0.0065 (1.26) |
| total · T · E | 198 | +0.190 (0.52) | – | – | – |
| total · T · D | 222 | -0.150 (-0.44) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._