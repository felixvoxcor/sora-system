# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **240** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 29 · -2%* | 68 · -2% | 107 · -9% | 160 · -20% | 185 · -15% | 29 · -1%* |
| H6 | 34 · -16% | 72 · -16% | 128 · -5% | 188 · -9% | 205 · -8% | 35 · -2% |
| D | 42 · -9% | 79 · -11% | 128 · -5% | 178 · -6% | 212 · -5% | 28 · +2%* |
| L | 46 · -25% | 83 · -13% | 119 · -2% | 172 · +1% | 200 · -1% | 37 · -27% |
| D+conf | 5 · +14%* | 11 · +4%* | 23 · +34%* | 35 · +26% | 45 · +11% | 11 · -12%* |
| D+fade | 25 · -17%* | 40 · -15% | 56 · -9% | 67 · -9% | 68 · -11% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 40 · -24% | 68 · -13% | 108 · -6% | 166 · -14% | 190 · -10% | 24 · -28%* |
| H6 | 49 · -3% | 82 · -5% | 126 · -8% | 186 · -9% | 216 · -8% | 24 · -27%* |
| D | 46 · -0% | 83 · -1% | 129 · -1% | 187 · -6% | 223 · -6% | 17 · -32%* |
| L | 42 · -9% | 77 · -1% | 121 · -9% | 165 · -3% | 202 · -6% | 35 · -24% |
| D+conf | 5 · -23%* | 12 · -5%* | 20 · +5%* | 37 · -2% | 48 · -0% | 2 · -100%* |
| D+fade | 21 · -0%* | 33 · -2% | 54 · -9% | 67 · -15% | 70 · -19% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 36 · -21% | 68 · -8% | 103 · -7% | 156 · -10% | 189 · -13% | 25 · +7%* |
| H6 | 45 · -26% | 85 · -11% | 120 · -10% | 190 · -4% | 212 · -4% | 28 · -5%* |
| D | 45 · -28% | 87 · -16% | 125 · -9% | 180 · -3% | 212 · -4% | 28 · -45%* |
| L | 56 · -30% | 86 · -17% | 121 · -6% | 173 · +2% | 203 · -3% | 33 · -17% |
| D+conf | 3 · +27%* | 16 · +28%* | 25 · +36%* | 40 · +25% | 50 · +24% | 8 · -67%* |
| D+fade | 32 · -25% | 49 · -20% | 62 · -31% | 80 · -29% | 82 · -29% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -10% | 70 · -18% | 111 · -12% | 166 · -14% | 184 · -15% | 30 · -23% |
| H6 | 51 · -27% | 90 · -15% | 139 · -8% | 196 · -12% | 216 · -7% | 24 · -31%* |
| D | 47 · -8% | 82 · -12% | 135 · -4% | 196 · -8% | 213 · -7% | 27 · -13%* |
| L | 49 · +5% | 74 · -12% | 123 · -13% | 179 · -12% | 209 · -14% | 27 · +43%* |
| D+conf | 2 · +91%* | 7 · -2%* | 20 · -21%* | 36 · -14% | 40 · -6% | 15 · -0%* |
| D+fade | 33 · -41% | 47 · -27% | 68 · -21% | 84 · -23% | 85 · -24% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 20 · -14%* | 60 · -14% | 81 · -10% | 121 · -7% | 168 · -1% | 46 · -33% |
| H6 | 21 · -28%* | 66 · -28% | 104 · -18% | 137 · -7% | 186 · -10% | 54 · -4% |
| D | 20 · -33%* | 68 · -18% | 106 · -10% | 148 · -12% | 190 · -6% | 50 · +3% |
| L | 20 · -42%* | 70 · -13% | 106 · -7% | 152 · -12% | 187 · -7% | 50 · -24% |
| D+conf | 2 · -4%* | 10 · +14%* | 21 · +9%* | 33 · +16% | 42 · +23% | 20 · +24%* |
| D+fade | 13 · -27%* | 37 · -33% | 54 · -19% | 67 · -26% | 72 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 127. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.215 (n=107) | +0.047 (n=128) | +0.008 (n=128) | -0.042 (n=119) | -0.043 (n=23) | -0.071 (n=56) |
| spread · B | +0.037 (n=108) | -0.040 (n=126) | -0.031 (n=129) | +0.033 (n=121) | -0.200 (n=20) | +0.037 (n=54) |
| ml · A | +0.000 (n=103) | -0.003 (n=120) | -0.001 (n=125) | +0.000 (n=121) | +0.003 (n=25) | -0.004 (n=62) |
| ml · B | -0.005 (n=111) | -0.003 (n=139) | -0.003 (n=135) | -0.001 (n=123) | -0.004 (n=20) | -0.001 (n=68) |
| total · T | +1.012 (n=81) | +0.385 (n=104) | +0.132 (n=106) | +0.009 (n=106) | -0.143 (n=21) | +0.241 (n=54) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 214 | -0.219 (-0.63) | – | – | – |
| spread · A · D | 240 | -0.211 (-0.71) | – | – | – |
| spread · B · E | 214 | -0.374 (-1.21) | – | – | – |
| spread · B · D | 240 | -0.278 (-0.93) | – | – | – |
| ml · A · E | 214 | – | 0.2173 | 0.2083 | +0.0089 (1.93) |
| ml · A · D | 240 | – | 0.2154 | 0.2062 | +0.0091 (1.90) |
| ml · B · E | 214 | – | 0.2166 | 0.2083 | +0.0083 (1.53) |
| ml · B · D | 240 | – | 0.2145 | 0.2062 | +0.0083 (1.68) |
| total · T · E | 214 | +0.217 (0.61) | – | – | – |
| total · T · D | 240 | -0.187 (-0.58) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._