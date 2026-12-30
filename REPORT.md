# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **449** · ventana E (24 h) **433**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 490 · capturados **449 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 490 · capturados **433 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 337 | +0.003 | [-0.120, +0.126] | 0.05 | 0.481 | -5.44% |
| A (A@D) | 2 | 249 | +0.024 | [-0.127, +0.175] | 0.31 | 0.377 | -2.75% |
| A (A@D) | 3 | 158 | -0.006 | [-0.194, +0.182] | -0.07 | 0.526 | -8.46% |
| B (B@D) | 1 | 349 | +0.077 | [-0.048, +0.203] | 1.21 | 0.113 | -5.64% |
| B (B@D) | 2 | 245 | +0.053 | [-0.092, +0.198] | 0.72 | 0.235 | -4.47% |
| B (B@D) | 3 | 174 | +0.006 | [-0.163, +0.175] | 0.07 | 0.473 | -2.70% |
| C (A@E) | 1 | 327 | +0.040 | [-0.173, +0.253] | 0.37 | 0.357 | -13.15% |
| C (A@E) | 2 | 222 | +0.086 | [-0.164, +0.336] | 0.67 | 0.250 | -7.26% |
| C (A@E) | 3 | 151 | +0.086 | [-0.219, +0.391] | 0.56 | 0.289 | -5.41% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (249/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (245/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (222/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.014, t = 0.86
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.11

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 54533 en 496 partidos · cambios de lesiones registrados: 3473

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._