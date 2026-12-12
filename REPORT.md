# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **315** · ventana E (24 h) **316**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 356 · capturados **315 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 356 · capturados **316 (89%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 230 | -0.004 | [-0.140, +0.131] | -0.06 | 0.525 | -8.89% |
| A (A@D) | 2 | 170 | -0.012 | [-0.178, +0.155] | -0.14 | 0.555 | -7.09% |
| A (A@D) | 3 | 110 | -0.145 | [-0.321, +0.030] | -1.65 | 0.949 | -13.67% |
| B (B@D) | 1 | 243 | -0.029 | [-0.162, +0.104] | -0.43 | 0.665 | -7.61% |
| B (B@D) | 2 | 169 | -0.030 | [-0.176, +0.117] | -0.40 | 0.654 | -4.40% |
| B (B@D) | 3 | 116 | -0.078 | [-0.233, +0.078] | -0.99 | 0.837 | -3.41% |
| C (A@E) | 1 | 235 | +0.170 | [-0.066, +0.406] | 1.42 | 0.078 | -23.65% |
| C (A@E) | 2 | 162 | +0.160 | [-0.117, +0.438] | 1.14 | 0.127 | -15.14% |
| C (A@E) | 3 | 106 | +0.123 | [-0.208, +0.453] | 0.74 | 0.232 | -11.86% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (170/500)** · SD observada 1.10 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (169/500)** · SD observada 0.97 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (162/500)** · SD observada 1.79 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.015, t = -0.79
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.003, t = -0.14

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 37740 en 364 partidos · cambios de lesiones registrados: 2466

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._