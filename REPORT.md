# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **425** · ventana E (24 h) **409**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 466 · capturados **425 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 466 · capturados **409 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 318 | +0.016 | [-0.112, +0.143] | 0.24 | 0.404 | -6.38% |
| A (A@D) | 2 | 235 | +0.038 | [-0.118, +0.195] | 0.48 | 0.315 | -5.05% |
| A (A@D) | 3 | 147 | +0.014 | [-0.182, +0.209] | 0.14 | 0.445 | -10.63% |
| B (B@D) | 1 | 331 | +0.094 | [-0.035, +0.222] | 1.44 | 0.076 | -5.10% |
| B (B@D) | 2 | 232 | +0.069 | [-0.077, +0.215] | 0.93 | 0.177 | -4.02% |
| B (B@D) | 3 | 163 | +0.031 | [-0.144, +0.205] | 0.35 | 0.365 | -1.98% |
| C (A@E) | 1 | 312 | +0.087 | [-0.125, +0.298] | 0.81 | 0.210 | -14.47% |
| C (A@E) | 2 | 210 | +0.110 | [-0.147, +0.366] | 0.84 | 0.200 | -8.31% |
| C (A@E) | 3 | 139 | +0.122 | [-0.194, +0.439] | 0.76 | 0.223 | -6.85% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (235/500)** · SD observada 1.22 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (232/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (210/500)** · SD observada 1.88 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.021, t = 1.19
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.13

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 52332 en 478 partidos · cambios de lesiones registrados: 3302

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._