# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **342** · ventana E (24 h) **340**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 383 · capturados **342 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 383 · capturados **340 (89%)** · sin cuotas 36 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 250 | +0.000 | [-0.133, +0.133] | 0.00 | 0.500 | -9.22% |
| A (A@D) | 2 | 188 | +0.000 | [-0.163, +0.163] | 0.00 | 0.500 | -6.73% |
| A (A@D) | 3 | 120 | -0.075 | [-0.258, +0.108] | -0.81 | 0.790 | -12.85% |
| B (B@D) | 1 | 261 | +0.008 | [-0.123, +0.139] | 0.12 | 0.454 | -6.65% |
| B (B@D) | 2 | 181 | -0.011 | [-0.150, +0.128] | -0.16 | 0.562 | -3.33% |
| B (B@D) | 3 | 126 | -0.063 | [-0.209, +0.082] | -0.86 | 0.805 | -1.91% |
| C (A@E) | 1 | 254 | +0.161 | [-0.062, +0.385] | 1.42 | 0.078 | -21.91% |
| C (A@E) | 2 | 177 | +0.158 | [-0.105, +0.421] | 1.19 | 0.118 | -13.77% |
| C (A@E) | 3 | 118 | +0.153 | [-0.160, +0.465] | 0.97 | 0.168 | -9.60% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (188/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (181/500)** · SD observada 0.95 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (177/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.004, t = -0.20
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.007, t = -0.39

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 41512 en 396 partidos · cambios de lesiones registrados: 2665

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._