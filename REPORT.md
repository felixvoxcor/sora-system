# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **392** · ventana E (24 h) **381**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 433 · capturados **392 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 433 · capturados **381 (88%)** · sin cuotas 45 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 291 | -0.007 | [-0.142, +0.128] | -0.10 | 0.540 | -6.18% |
| A (A@D) | 2 | 217 | +0.028 | [-0.137, +0.192] | 0.33 | 0.370 | -4.17% |
| A (A@D) | 3 | 136 | -0.007 | [-0.212, +0.198] | -0.07 | 0.528 | -9.01% |
| B (B@D) | 1 | 304 | +0.069 | [-0.066, +0.204] | 1.01 | 0.157 | -6.01% |
| B (B@D) | 2 | 215 | +0.070 | [-0.086, +0.226] | 0.88 | 0.189 | -3.51% |
| B (B@D) | 3 | 152 | +0.039 | [-0.146, +0.225] | 0.42 | 0.337 | +0.11% |
| C (A@E) | 1 | 289 | +0.076 | [-0.141, +0.294] | 0.69 | 0.246 | -16.86% |
| C (A@E) | 2 | 195 | +0.092 | [-0.167, +0.351] | 0.70 | 0.241 | -9.02% |
| C (A@E) | 3 | 130 | +0.108 | [-0.202, +0.417] | 0.69 | 0.246 | -6.22% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (217/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (215/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (195/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.017, t = 0.96
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.003, t = 0.19

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 47401 en 437 partidos · cambios de lesiones registrados: 3057

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._