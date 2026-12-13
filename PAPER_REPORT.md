# Apuestas ficticias (laboratorio exploratorio, precios reales de ESPN/DraftKings)

Partidos liquidados con evaluacion: **292** · version p1.0 · unidad fija 1u por apuesta · `*` = menos de 30 apuestas (no interpretable).

Niveles de riesgo L1 (muy selectivo) a L5 (casi todo): umbral del borde en puntos. Spread/ML: 4·3·2·1·0.5. Total: 6·4·3·2·1. Cada celda: apuestas · ROI.

### SPREAD · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 37 · -2% | 84 · -11% | 134 · -12% | 194 · -18% | 229 · -12% | 34 · -5% |
| H6 | 43 · -16% | 89 · -17% | 158 · -7% | 225 · -9% | 251 · -8% | 41 · -7% |
| D | 51 · -14% | 99 · -14% | 157 · -5% | 214 · -6% | 259 · -5% | 33 · -2% |
| L | 59 · -32% | 105 · -15% | 147 · -4% | 213 · -2% | 248 · -3% | 41 · -25% |
| D+conf | 6 · +26%* | 15 · +27%* | 28 · +37%* | 42 · +28% | 56 · +13% | 12 · -4%* |
| D+fade | 30 · -24% | 48 · -17% | 66 · -8% | 79 · -9% | 80 · -10% | – |

### SPREAD · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 51 · -21% | 86 · -11% | 136 · -6% | 204 · -11% | 233 · -7% | 30 · -24% |
| H6 | 67 · -4% | 106 · -7% | 159 · -8% | 227 · -9% | 260 · -8% | 32 · -28% |
| D | 62 · -2% | 106 · -5% | 157 · -4% | 229 · -8% | 270 · -8% | 22 · -22%* |
| L | 56 · -15% | 98 · -5% | 152 · -10% | 203 · -6% | 247 · -9% | 42 · -28% |
| D+conf | 7 · +9%* | 17 · -10%* | 25 · -1%* | 43 · -6% | 54 · -4% | 4 · -6%* |
| D+fade | 27 · -2%* | 42 · -5% | 64 · -8% | 83 · -16% | 88 · -18% | 1 · -100%* |

### ML · modelo A

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 43 · -29% | 85 · -17% | 127 · -16% | 191 · -13% | 228 · -15% | 35 · +14% |
| H6 | 56 · -31% | 100 · -15% | 147 · -16% | 227 · -8% | 256 · -5% | 36 · -6% |
| D | 55 · -30% | 105 · -22% | 151 · -13% | 223 · -6% | 260 · -5% | 32 · -30% |
| L | 69 · -33% | 105 · -23% | 149 · -10% | 218 · -3% | 252 · -4% | 36 · -10% |
| D+conf | 4 · -5%* | 19 · +24%* | 30 · +30% | 47 · +17% | 58 · +16% | 8 · -67%* |
| D+fade | 38 · -30% | 56 · -25% | 70 · -32% | 95 · -31% | 97 · -30% | – |

### ML · modelo B

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 54 · -14% | 89 · -19% | 140 · -15% | 203 · -14% | 229 · -14% | 34 · -25% |
| H6 | 68 · -21% | 116 · -14% | 169 · -11% | 236 · -12% | 262 · -9% | 30 · -15% |
| D | 62 · -4% | 103 · -7% | 165 · -4% | 235 · -8% | 261 · -8% | 31 · -10% |
| L | 63 · +3% | 96 · -11% | 150 · -10% | 216 · -10% | 253 · -12% | 35 · +22% |
| D+conf | 4 · +89%* | 10 · +6%* | 25 · -22%* | 42 · -14% | 46 · -7% | 17 · -1%* |
| D+fade | 37 · -28% | 55 · -14% | 79 · -14% | 99 · -16% | 102 · -19% | 2 · -18%* |

### TOTAL · modelo T

| Entrada | L1 | L2 | L3 | L4 | L5 | sin apostar (<L5) |
|---|---|---|---|---|---|---|
| E | 22 · -13%* | 67 · -15% | 94 · -9% | 142 · -5% | 203 · -1% | 60 · -33% |
| H6 | 24 · -29%* | 76 · -27% | 119 · -18% | 162 · -8% | 223 · -11% | 69 · -3% |
| D | 25 · -39%* | 79 · -18% | 123 · -11% | 172 · -14% | 227 · -8% | 65 · -3% |
| L | 27 · -50%* | 82 · -14% | 123 · -9% | 177 · -14% | 229 · -8% | 60 · -21% |
| D+conf | 3 · +28%* | 11 · +21%* | 22 · +13%* | 35 · +20% | 48 · +27% | 25 · +14%* |
| D+fade | 16 · -40%* | 44 · -30% | 63 · -18% | 81 · -27% | 90 · -21% | – |

## Celdas que sobreviven a la correccion por multiples comparaciones

Celdas evaluables: 130. Con tantas celdas, aparecen 'ganadoras' por azar: solo cuenta lo que pasa BH (q=0.10).

**Ninguna.** Las celdas positivas son compatibles con ruido.

## CLV medio por entrada (apuestas nivel L3 o mas; positivo = el mercado se movio hacia nuestro lado)

| Mercado · modelo | E | H6 | D | L | D+conf | D+fade |
|---|---|---|---|---|---|---|
| spread · A | +0.157 (n=134) | -0.006 (n=158) | -0.038 (n=157) | -0.027 (n=147) | -0.036 (n=28) | -0.106 (n=66) |
| spread · B | +0.015 (n=136) | +0.006 (n=159) | -0.025 (n=157) | +0.053 (n=152) | -0.160 (n=25) | +0.016 (n=64) |
| ml · A | -0.002 (n=127) | -0.003 (n=147) | -0.002 (n=151) | -0.000 (n=149) | +0.000 (n=30) | -0.005 (n=70) |
| ml · B | -0.006 (n=140) | -0.002 (n=169) | -0.002 (n=165) | -0.000 (n=150) | -0.003 (n=25) | -0.001 (n=79) |
| total · T | +0.957 (n=94) | +0.303 (n=119) | +0.106 (n=123) | +0.024 (n=123) | -0.136 (n=22) | +0.222 (n=63) |

## Eficiencia del mercado (todos los partidos, sin umbral)

Pendiente de (resultado - linea) sobre (modelo - linea): 0 = el mercado ya lo incorpora todo; 1 = el modelo acierta cuanto se desvia. En moneyline: Brier del modelo vs el del mercado (menor = mejor).

| Mercado · modelo · entrada | n | pendiente (t) | Brier modelo | Brier mercado | dif (t) |
|---|---|---|---|---|---|
| spread · A · E | 263 | -0.200 (-0.63) | – | – | – |
| spread · A · D | 292 | -0.133 (-0.48) | – | – | – |
| spread · B · E | 263 | -0.271 (-0.98) | – | – | – |
| spread · B · D | 292 | -0.200 (-0.75) | – | – | – |
| ml · A · E | 263 | – | 0.2248 | 0.2136 | +0.0113 (2.71) |
| ml · A · D | 292 | – | 0.2231 | 0.2130 | +0.0101 (2.28) |
| ml · B · E | 263 | – | 0.2248 | 0.2136 | +0.0112 (2.21) |
| ml · B · D | 292 | – | 0.2237 | 0.2130 | +0.0107 (2.25) |
| total · T · E | 263 | +0.119 (0.37) | – | – | – |
| total · T · D | 292 | -0.292 (-1.01) | – | – | – |

_Papel, no dinero. Nada aqui modifica el protocolo ni autoriza apostar (ver FALSIFICATION.md y PAPER_BETS.md)._