# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **468** · ventana E (24 h) **447**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 509 · capturados **468 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 509 · capturados **447 (88%)** · sin cuotas 55 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 352 | +0.009 | [-0.111, +0.128] | 0.14 | 0.444 | -6.23% |
| A (A@D) | 2 | 261 | +0.031 | [-0.115, +0.176] | 0.42 | 0.339 | -3.57% |
| A (A@D) | 3 | 165 | -0.012 | [-0.193, +0.169] | -0.13 | 0.552 | -8.84% |
| B (B@D) | 1 | 362 | +0.080 | [-0.042, +0.202] | 1.29 | 0.099 | -5.89% |
| B (B@D) | 2 | 256 | +0.051 | [-0.089, +0.191] | 0.71 | 0.238 | -4.86% |
| B (B@D) | 3 | 182 | -0.005 | [-0.169, +0.158] | -0.07 | 0.526 | -2.77% |
| C (A@E) | 1 | 339 | +0.050 | [-0.156, +0.256] | 0.48 | 0.316 | -12.86% |
| C (A@E) | 2 | 230 | +0.091 | [-0.151, +0.334] | 0.74 | 0.229 | -7.20% |
| C (A@E) | 3 | 157 | +0.096 | [-0.199, +0.390] | 0.64 | 0.262 | -5.41% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (261/500)** · SD observada 1.19 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (256/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (230/500)** · SD observada 1.87 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.93
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 57053 en 519 partidos · cambios de lesiones registrados: 3640

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._