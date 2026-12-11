# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **308** · ventana E (24 h) **309**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 349 · capturados **308 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 349 · capturados **309 (89%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 223 | -0.009 | [-0.148, +0.131] | -0.13 | 0.550 | -7.70% |
| A (A@D) | 2 | 164 | -0.018 | [-0.190, +0.154] | -0.21 | 0.583 | -5.96% |
| A (A@D) | 3 | 106 | -0.151 | [-0.333, +0.031] | -1.65 | 0.949 | -10.42% |
| B (B@D) | 1 | 237 | -0.025 | [-0.162, +0.111] | -0.37 | 0.643 | -6.86% |
| B (B@D) | 2 | 164 | -0.030 | [-0.182, +0.121] | -0.40 | 0.654 | -3.79% |
| B (B@D) | 3 | 112 | -0.080 | [-0.242, +0.081] | -0.99 | 0.837 | -3.33% |
| C (A@E) | 1 | 228 | +0.175 | [-0.068, +0.418] | 1.42 | 0.078 | -22.97% |
| C (A@E) | 2 | 157 | +0.159 | [-0.127, +0.445] | 1.10 | 0.136 | -12.44% |
| C (A@E) | 3 | 102 | +0.127 | [-0.216, +0.471] | 0.74 | 0.232 | -8.40% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (164/500)** · SD observada 1.12 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (164/500)** · SD observada 0.98 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (157/500)** · SD observada 1.81 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.015, t = -0.81
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.07

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 37203 en 356 partidos · cambios de lesiones registrados: 2441

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._