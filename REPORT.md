# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **435** · ventana E (24 h) **419**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 476 · capturados **435 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 476 · capturados **419 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 326 | +0.018 | [-0.107, +0.143] | 0.29 | 0.386 | -5.20% |
| A (A@D) | 2 | 243 | +0.041 | [-0.111, +0.193] | 0.53 | 0.298 | -3.50% |
| A (A@D) | 3 | 153 | +0.020 | [-0.170, +0.210] | 0.20 | 0.419 | -9.20% |
| B (B@D) | 1 | 338 | +0.101 | [-0.027, +0.228] | 1.55 | 0.061 | -5.39% |
| B (B@D) | 2 | 237 | +0.084 | [-0.062, +0.231] | 1.14 | 0.128 | -3.66% |
| B (B@D) | 3 | 167 | +0.036 | [-0.137, +0.208] | 0.41 | 0.341 | -2.05% |
| C (A@E) | 1 | 318 | +0.044 | [-0.172, +0.260] | 0.40 | 0.345 | -13.68% |
| C (A@E) | 2 | 215 | +0.088 | [-0.165, +0.342] | 0.69 | 0.246 | -7.76% |
| C (A@E) | 3 | 144 | +0.090 | [-0.221, +0.402] | 0.57 | 0.284 | -6.08% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (243/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (237/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (215/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.018, t = 1.06
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.22

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 52803 en 480 partidos · cambios de lesiones registrados: 3358

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._