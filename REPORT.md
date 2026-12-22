# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **387** · ventana E (24 h) **377**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 428 · capturados **387 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 428 · capturados **377 (88%)** · sin cuotas 44 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 287 | -0.014 | [-0.151, +0.123] | -0.20 | 0.579 | -6.88% |
| A (A@D) | 2 | 214 | +0.023 | [-0.143, +0.190] | 0.28 | 0.391 | -5.52% |
| A (A@D) | 3 | 134 | -0.015 | [-0.222, +0.192] | -0.14 | 0.556 | -10.51% |
| B (B@D) | 1 | 300 | +0.063 | [-0.073, +0.200] | 0.91 | 0.181 | -6.05% |
| B (B@D) | 2 | 211 | +0.062 | [-0.097, +0.220] | 0.77 | 0.222 | -3.52% |
| B (B@D) | 3 | 149 | +0.027 | [-0.161, +0.215] | 0.28 | 0.389 | -0.47% |
| C (A@E) | 1 | 286 | +0.084 | [-0.134, +0.301] | 0.76 | 0.224 | -17.99% |
| C (A@E) | 2 | 193 | +0.083 | [-0.178, +0.344] | 0.63 | 0.266 | -10.02% |
| C (A@E) | 3 | 130 | +0.108 | [-0.202, +0.417] | 0.69 | 0.246 | -6.22% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (214/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (211/500)** · SD observada 1.17 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo C (A@E): **EN CURSO (193/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 0.90
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.003, t = 0.15

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 47388 en 435 partidos · cambios de lesiones registrados: 3056

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._