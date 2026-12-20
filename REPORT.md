# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **373** · ventana E (24 h) **367**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 414 · capturados **373 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 414 · capturados **367 (89%)** · sin cuotas 40 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 276 | -0.018 | [-0.158, +0.121] | -0.26 | 0.601 | -8.01% |
| A (A@D) | 2 | 206 | +0.015 | [-0.155, +0.184] | 0.17 | 0.433 | -6.48% |
| A (A@D) | 3 | 130 | -0.046 | [-0.254, +0.162] | -0.44 | 0.669 | -12.14% |
| B (B@D) | 1 | 287 | +0.073 | [-0.063, +0.209] | 1.06 | 0.145 | -5.09% |
| B (B@D) | 2 | 201 | +0.080 | [-0.075, +0.234] | 1.02 | 0.155 | -2.49% |
| B (B@D) | 3 | 140 | +0.043 | [-0.137, +0.223] | 0.47 | 0.320 | +0.51% |
| C (A@E) | 1 | 277 | +0.112 | [-0.108, +0.332] | 1.00 | 0.159 | -18.06% |
| C (A@E) | 2 | 187 | +0.107 | [-0.155, +0.369] | 0.81 | 0.211 | -10.17% |
| C (A@E) | 3 | 125 | +0.120 | [-0.192, +0.432] | 0.76 | 0.224 | -7.01% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (206/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (201/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (187/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.013, t = 0.72
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.24

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 45154 en 425 partidos · cambios de lesiones registrados: 2928

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._