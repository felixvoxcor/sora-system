# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **460** · ventana E (24 h) **440**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 501 · capturados **460 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 501 · capturados **440 (88%)** · sin cuotas 54 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 345 | +0.017 | [-0.104, +0.138] | 0.28 | 0.389 | -6.00% |
| A (A@D) | 2 | 255 | +0.039 | [-0.109, +0.188] | 0.52 | 0.302 | -3.57% |
| A (A@D) | 3 | 162 | +0.000 | [-0.184, +0.184] | 0.00 | 0.500 | -9.55% |
| B (B@D) | 1 | 357 | +0.078 | [-0.045, +0.202] | 1.25 | 0.107 | -6.16% |
| B (B@D) | 2 | 252 | +0.052 | [-0.091, +0.194] | 0.71 | 0.238 | -4.87% |
| B (B@D) | 3 | 179 | -0.006 | [-0.171, +0.160] | -0.07 | 0.526 | -3.29% |
| C (A@E) | 1 | 333 | +0.045 | [-0.164, +0.255] | 0.42 | 0.336 | -13.00% |
| C (A@E) | 2 | 225 | +0.080 | [-0.167, +0.327] | 0.64 | 0.262 | -7.66% |
| C (A@E) | 3 | 152 | +0.079 | [-0.224, +0.382] | 0.51 | 0.304 | -6.03% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (255/500)** · SD observada 1.20 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (252/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (225/500)** · SD observada 1.88 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 1.01
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.09

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 56168 en 506 partidos · cambios de lesiones registrados: 3573

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._