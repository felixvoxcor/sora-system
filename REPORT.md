# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **461** · ventana E (24 h) **441**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 502 · capturados **461 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 502 · capturados **441 (88%)** · sin cuotas 54 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 346 | +0.014 | [-0.106, +0.135] | 0.24 | 0.407 | -6.27% |
| A (A@D) | 2 | 256 | +0.035 | [-0.113, +0.183] | 0.47 | 0.320 | -3.95% |
| A (A@D) | 3 | 163 | -0.006 | [-0.189, +0.177] | -0.07 | 0.526 | -10.11% |
| B (B@D) | 1 | 357 | +0.078 | [-0.045, +0.202] | 1.25 | 0.107 | -6.16% |
| B (B@D) | 2 | 252 | +0.052 | [-0.091, +0.194] | 0.71 | 0.238 | -4.87% |
| B (B@D) | 3 | 179 | -0.006 | [-0.171, +0.160] | -0.07 | 0.526 | -3.29% |
| C (A@E) | 1 | 334 | +0.042 | [-0.167, +0.251] | 0.39 | 0.347 | -13.26% |
| C (A@E) | 2 | 226 | +0.075 | [-0.171, +0.321] | 0.60 | 0.274 | -8.07% |
| C (A@E) | 3 | 153 | +0.072 | [-0.230, +0.374] | 0.47 | 0.319 | -6.65% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (256/500)** · SD observada 1.20 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (252/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (226/500)** · SD observada 1.88 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.97
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.000, t = -0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 56198 en 507 partidos · cambios de lesiones registrados: 3582

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._