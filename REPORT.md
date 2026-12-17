# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **353** · ventana E (24 h) **349**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 394 · capturados **353 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 394 · capturados **349 (89%)** · sin cuotas 38 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 260 | +0.004 | [-0.137, +0.145] | 0.05 | 0.479 | -9.03% |
| A (A@D) | 2 | 195 | +0.015 | [-0.159, +0.190] | 0.17 | 0.431 | -7.17% |
| A (A@D) | 3 | 124 | -0.032 | [-0.245, +0.180] | -0.30 | 0.618 | -12.61% |
| B (B@D) | 1 | 270 | +0.030 | [-0.109, +0.168] | 0.42 | 0.337 | -5.51% |
| B (B@D) | 2 | 188 | +0.016 | [-0.139, +0.171] | 0.20 | 0.420 | -1.84% |
| B (B@D) | 3 | 130 | -0.023 | [-0.204, +0.158] | -0.25 | 0.599 | -0.57% |
| C (A@E) | 1 | 262 | +0.160 | [-0.062, +0.383] | 1.42 | 0.079 | -20.64% |
| C (A@E) | 2 | 180 | +0.144 | [-0.115, +0.404] | 1.10 | 0.137 | -13.04% |
| C (A@E) | 3 | 120 | +0.133 | [-0.176, +0.442] | 0.85 | 0.197 | -9.48% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (195/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (188/500)** · SD observada 1.08 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (180/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.23 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.012, t = 0.66
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.014, t = -0.73

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 42532 en 398 partidos · cambios de lesiones registrados: 2721

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._