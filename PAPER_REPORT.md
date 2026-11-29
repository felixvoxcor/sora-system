# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **214** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 25 · +7%* | 59 · +0% | 93 · -8% | 143 · -20% | 162 · -14% | 28 · -5%* |
| H6 | 30 · -18% | 66 · -14% | 112 · -3% | 164 · -8% | 180 · -7% | 34 · -5% |
| D | 37 · -13% | 70 · -11% | 113 · -2% | 157 · -5% | 188 · -5% | 26 · +3%* |
| L | 39 · -22% | 74 · -12% | 106 · -1% | 152 · +3% | 177 · -1% | 34 · -26% |
| D+conf | 5 · +14%* | 11 · +4%* | 20 · +45%* | 28 · +31%* | 36 · +12% | 10 · -3%* |
| D+fade | 21 · -19%* | 34 · -17% | 48 · -5% | 58 · -9% | 59 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · -20% | 61 · -12% | 95 · -8% | 147 · -12% | 168 · -7% | 22 · -31%* |
| H6 | 44 · -1% | 74 · -3% | 113 · -8% | 167 · -8% | 193 · -7% | 21 · -26%* |
| D | 42 · -5% | 72 · -2% | 115 · -1% | 167 · -5% | 198 · -6% | 16 · -28%* |
| L | 38 · -15% | 71 · -6% | 109 · -8% | 147 · -2% | 180 · -6% | 31 · -27% |
| D+conf | 5 · -23%* | 11 · +4%* | 18 · +17%* | 32 · +8% | 40 · +5% | 2 · -100%* |
| D+fade | 19 · +0%* | 28 · -5%* | 48 · -9% | 60 · -15% | 62 · -18% | – |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 31 · -32% | 58 · -16% | 90 · -14% | 141 · -14% | 169 · -17% | 21 · +9%* |
| H6 | 40 · -44% | 77 · -16% | 106 · -16% | 168 · -10% | 188 · -10% | 26 · +3%* |
| D | 40 · -47% | 78 · -23% | 111 · -13% | 160 · -6% | 188 · -7% | 26 · -53%* |
| L | 49 · -43% | 78 · -23% | 109 · -10% | 155 · -1% | 181 · -6% | 29 · -20%* |
| D+conf | 3 · +27%* | 15 · +36%* | 22 · +39%* | 34 · +23% | 42 · +23% | 7 · -62%* |
| D+fade | 27 · -53%* | 43 · -35% | 54 · -44% | 69 · -39% | 70 · -40% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 39 · -18% | 65 · -26% | 98 · -14% | 148 · -16% | 164 · -16% | 26 · -41%* |
| H6 | 47 · -34% | 82 · -18% | 125 · -12% | 173 · -17% | 193 · -11% | 21 · -39%* |
| D | 42 · -19% | 75 · -20% | 120 · -8% | 174 · -10% | 190 · -9% | 24 · -25%* |
| L | 45 · -6% | 70 · -20% | 111 · -20% | 157 · -15% | 185 · -16% | 25 · +39%* |
| D+conf | 2 · +91%* | 7 · -2%* | 18 · -12%* | 30 · -8% | 33 · +3% | 12 · -21%* |
| D+fade | 29 · -64%* | 41 · -46% | 58 · -35% | 73 · -34% | 74 · -34% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 19 · -19%* | 57 · -13% | 76 · -10% | 107 · -11% | 147 · -4% | 43 · -38% |
| H6 | 17 · -33%* | 59 · -26% | 94 · -19% | 124 · -8% | 164 · -9% | 50 · -4% |
| D | 17 · -32%* | 62 · -17% | 95 · -9% | 133 · -12% | 168 · -7% | 46 · -5% |
| L | 18 · -36%* | 64 · -11% | 95 · -4% | 135 · -12% | 165 · -7% | 46 · -26% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 32 · +14% | 40 · +20% | 18 · +17%* |
| D+fade | 11 · -31%* | 34 · -38% | 47 · -23% | 59 · -29% | 63 · -24% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 123. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.194 (n=93) | -0.009 (n=112) | +0.000 (n=113) | -0.057 (n=106) | -0.150 (n=20) | -0.083 (n=48) |
| spread · B | +0.074 (n=95) | -0.062 (n=113) | +0.009 (n=115) | +0.028 (n=109) | -0.167 (n=18) | +0.042 (n=48) |
| ml · A | -0.000 (n=90) | -0.002 (n=106) | -0.001 (n=111) | +0.000 (n=109) | +0.001 (n=22) | -0.003 (n=54) |
| ml · B | -0.005 (n=98) | -0.003 (n=125) | -0.002 (n=120) | -0.001 (n=111) | -0.005 (n=18) | -0.001 (n=58) |
| total · T | +0.974 (n=76) | +0.330 (n=94) | +0.126 (n=95) | +0.021 (n=95) | -0.143 (n=21) | +0.191 (n=47) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 190 | -0.226 (-0.61) | – | – | – |
| spread · A · D | 214 | -0.148 (-0.46) | – | – | – |
| spread · B · E | 190 | -0.499 (-1.48) | – | – | – |
| spread · B · D | 214 | -0.286 (-0.90) | – | – | – |
| ml · A · E | 190 | – | 0.2137 | 0.2036 | +0.0101 (2.12) |
| ml · A · D | 214 | – | 0.2103 | 0.2001 | +0.0102 (2.05) |
| ml · B · E | 190 | – | 0.2134 | 0.2036 | +0.0098 (1.80) |
| ml · B · D | 214 | – | 0.2086 | 0.2001 | +0.0085 (1.66) |
| total · T · E | 190 | +0.192 (0.51) | – | – | – |
| total · T · D | 214 | -0.144 (-0.41) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._