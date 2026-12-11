# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **306** · ventana E (24 h) **307**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 347 · capturados **306 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 347 · capturados **307 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 221 | -0.005 | [-0.145, +0.136] | -0.06 | 0.525 | -7.71% |
| A (A@D) | 2 | 162 | -0.012 | [-0.186, +0.161] | -0.14 | 0.556 | -5.95% |
| A (A@D) | 3 | 104 | -0.144 | [-0.329, +0.040] | -1.55 | 0.938 | -10.48% |
| B (B@D) | 1 | 235 | -0.021 | [-0.159, +0.116] | -0.31 | 0.620 | -6.86% |
| B (B@D) | 2 | 162 | -0.025 | [-0.177, +0.128] | -0.32 | 0.625 | -3.74% |
| B (B@D) | 3 | 111 | -0.072 | [-0.234, +0.090] | -0.88 | 0.810 | -2.46% |
| C (A@E) | 1 | 227 | +0.181 | [-0.063, +0.424] | 1.46 | 0.073 | -22.63% |
| C (A@E) | 2 | 156 | +0.167 | [-0.121, +0.454] | 1.15 | 0.127 | -11.87% |
| C (A@E) | 3 | 101 | +0.139 | [-0.208, +0.485] | 0.79 | 0.215 | -7.50% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (162/500)** · SD observada 1.12 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (162/500)** · SD observada 0.98 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (156/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.015, t = -0.77
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.000, t = 0.00

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 37196 en 356 partidos · cambios de lesiones registrados: 2438

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._