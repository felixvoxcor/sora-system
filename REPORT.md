# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **409** · ventana E (24 h) **396**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 450 · capturados **409 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 450 · capturados **396 (88%)** · sin cuotas 47 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 306 | +0.010 | [-0.121, +0.141] | 0.15 | 0.442 | -7.03% |
| A (A@D) | 2 | 226 | +0.040 | [-0.121, +0.201] | 0.49 | 0.314 | -4.62% |
| A (A@D) | 3 | 142 | +0.007 | [-0.194, +0.208] | 0.07 | 0.472 | -10.18% |
| B (B@D) | 1 | 319 | +0.088 | [-0.044, +0.220] | 1.31 | 0.096 | -6.25% |
| B (B@D) | 2 | 224 | +0.067 | [-0.083, +0.217] | 0.88 | 0.190 | -3.98% |
| B (B@D) | 3 | 157 | +0.032 | [-0.148, +0.212] | 0.35 | 0.363 | -0.67% |
| C (A@E) | 1 | 300 | +0.093 | [-0.124, +0.311] | 0.84 | 0.200 | -15.47% |
| C (A@E) | 2 | 203 | +0.118 | [-0.145, +0.382] | 0.89 | 0.189 | -7.95% |
| C (A@E) | 3 | 136 | +0.147 | [-0.175, +0.469] | 0.90 | 0.184 | -4.80% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (226/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (224/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (203/500)** · SD observada 1.90 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.019, t = 1.08
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.21

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 49685 en 453 partidos · cambios de lesiones registrados: 3183

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._