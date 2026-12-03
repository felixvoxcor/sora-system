# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **276** · ventana E (24 h) **277**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 317 · capturados **276 (87%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 317 · capturados **277 (87%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 200 | +0.030 | [-0.121, +0.181] | 0.39 | 0.348 | -7.60% |
| A (A@D) | 2 | 145 | +0.034 | [-0.153, +0.222] | 0.36 | 0.359 | -5.49% |
| A (A@D) | 3 | 92 | -0.087 | [-0.285, +0.111] | -0.87 | 0.807 | -9.22% |
| B (B@D) | 1 | 210 | -0.024 | [-0.175, +0.127] | -0.31 | 0.622 | -7.55% |
| B (B@D) | 2 | 145 | -0.021 | [-0.189, +0.147] | -0.24 | 0.596 | -2.90% |
| B (B@D) | 3 | 95 | -0.074 | [-0.257, +0.110] | -0.80 | 0.786 | -0.00% |
| C (A@E) | 1 | 207 | +0.217 | [-0.038, +0.473] | 1.68 | 0.048 | -22.54% |
| C (A@E) | 2 | 138 | +0.217 | [-0.086, +0.521] | 1.42 | 0.079 | -11.45% |
| C (A@E) | 3 | 91 | +0.154 | [-0.217, +0.525] | 0.82 | 0.206 | -3.56% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (145/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (145/500)** · SD observada 1.02 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (138/500)** · SD observada 1.80 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.006, t = -0.28
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.009, t = -0.43

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 32501 en 323 partidos · cambios de lesiones registrados: 2250

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._