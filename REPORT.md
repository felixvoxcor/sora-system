# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **355** · ventana E (24 h) **351**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 396 · capturados **355 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 396 · capturados **351 (89%)** · sin cuotas 38 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 262 | -0.015 | [-0.159, +0.128] | -0.21 | 0.583 | -9.00% |
| A (A@D) | 2 | 195 | +0.015 | [-0.159, +0.190] | 0.17 | 0.431 | -7.17% |
| A (A@D) | 3 | 124 | -0.032 | [-0.245, +0.180] | -0.30 | 0.618 | -12.61% |
| B (B@D) | 1 | 272 | +0.048 | [-0.093, +0.188] | 0.67 | 0.252 | -5.50% |
| B (B@D) | 2 | 190 | +0.042 | [-0.117, +0.201] | 0.52 | 0.301 | -1.87% |
| B (B@D) | 3 | 132 | +0.015 | [-0.174, +0.204] | 0.16 | 0.437 | -0.63% |
| C (A@E) | 1 | 264 | +0.140 | [-0.083, +0.363] | 1.24 | 0.109 | -20.53% |
| C (A@E) | 2 | 180 | +0.144 | [-0.115, +0.404] | 1.10 | 0.137 | -13.04% |
| C (A@E) | 3 | 120 | +0.133 | [-0.176, +0.442] | 0.85 | 0.197 | -9.48% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (195/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (190/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (180/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.23 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.011, t = 0.58
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.005, t = -0.25

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 42855 en 403 partidos · cambios de lesiones registrados: 2763

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._