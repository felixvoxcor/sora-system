# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **469** · ventana E (24 h) **448**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 510 · capturados **469 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 510 · capturados **448 (88%)** · sin cuotas 55 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 353 | +0.008 | [-0.110, +0.127] | 0.14 | 0.444 | -6.49% |
| A (A@D) | 2 | 262 | +0.031 | [-0.114, +0.175] | 0.42 | 0.339 | -3.94% |
| A (A@D) | 3 | 166 | -0.012 | [-0.192, +0.168] | -0.13 | 0.552 | -9.39% |
| B (B@D) | 1 | 363 | +0.080 | [-0.042, +0.202] | 1.29 | 0.099 | -6.15% |
| B (B@D) | 2 | 256 | +0.051 | [-0.089, +0.191] | 0.71 | 0.238 | -4.86% |
| B (B@D) | 3 | 182 | -0.005 | [-0.169, +0.158] | -0.07 | 0.526 | -2.77% |
| C (A@E) | 1 | 340 | +0.050 | [-0.156, +0.256] | 0.48 | 0.316 | -13.12% |
| C (A@E) | 2 | 231 | +0.091 | [-0.150, +0.332] | 0.74 | 0.229 | -7.60% |
| C (A@E) | 3 | 158 | +0.095 | [-0.198, +0.388] | 0.64 | 0.262 | -6.01% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (262/500)** · SD observada 1.19 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (256/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (231/500)** · SD observada 1.86 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.93
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.000, t = 0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 57061 en 519 partidos · cambios de lesiones registrados: 3640

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._