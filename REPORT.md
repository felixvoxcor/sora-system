# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **472** · ventana E (24 h) **450**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 513 · capturados **472 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 513 · capturados **450 (88%)** · sin cuotas 56 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 355 | +0.008 | [-0.110, +0.127] | 0.14 | 0.444 | -6.49% |
| A (A@D) | 2 | 264 | +0.030 | [-0.113, +0.174] | 0.42 | 0.339 | -3.95% |
| A (A@D) | 3 | 168 | -0.012 | [-0.190, +0.166] | -0.13 | 0.552 | -9.34% |
| B (B@D) | 1 | 366 | +0.082 | [-0.039, +0.203] | 1.33 | 0.092 | -5.88% |
| B (B@D) | 2 | 259 | +0.054 | [-0.085, +0.193] | 0.77 | 0.222 | -4.49% |
| B (B@D) | 3 | 184 | -0.005 | [-0.167, +0.156] | -0.07 | 0.526 | -2.80% |
| C (A@E) | 1 | 342 | +0.064 | [-0.141, +0.270] | 0.62 | 0.269 | -12.50% |
| C (A@E) | 2 | 232 | +0.103 | [-0.138, +0.345] | 0.84 | 0.200 | -7.17% |
| C (A@E) | 3 | 159 | +0.113 | [-0.180, +0.406] | 0.76 | 0.223 | -5.40% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (264/500)** · SD observada 1.19 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (259/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (232/500)** · SD observada 1.87 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.94
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.06

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 57971 en 522 partidos · cambios de lesiones registrados: 3678

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._