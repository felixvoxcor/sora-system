# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **247** · ventana E (24 h) **253**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 288 · capturados **247 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 288 · capturados **253 (88%)** · sin cuotas 28 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 179 | +0.028 | [-0.135, +0.191] | 0.34 | 0.368 | -8.48% |
| A (A@D) | 2 | 132 | +0.023 | [-0.176, +0.222] | 0.23 | 0.411 | -4.82% |
| A (A@D) | 3 | 85 | -0.059 | [-0.268, +0.150] | -0.56 | 0.712 | -10.57% |
| B (B@D) | 1 | 188 | +0.000 | [-0.163, +0.163] | 0.00 | 0.500 | -3.72% |
| B (B@D) | 2 | 132 | +0.023 | [-0.156, +0.201] | 0.25 | 0.401 | +1.02% |
| B (B@D) | 3 | 87 | -0.034 | [-0.225, +0.156] | -0.36 | 0.640 | +2.81% |
| C (A@E) | 1 | 189 | +0.175 | [-0.095, +0.444] | 1.28 | 0.101 | -25.30% |
| C (A@E) | 2 | 125 | +0.160 | [-0.163, +0.483] | 0.98 | 0.164 | -12.96% |
| C (A@E) | 3 | 84 | +0.095 | [-0.291, +0.482] | 0.49 | 0.313 | -4.65% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (132/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (132/500)** · SD observada 1.04 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (125/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.007, t = -0.34
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 29336 en 296 partidos · cambios de lesiones registrados: 2053

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._