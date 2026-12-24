# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **411** · ventana E (24 h) **398**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 452 · capturados **411 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 452 · capturados **398 (88%)** · sin cuotas 47 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 307 | +0.007 | [-0.124, +0.137] | 0.10 | 0.461 | -7.33% |
| A (A@D) | 2 | 227 | +0.035 | [-0.126, +0.196] | 0.43 | 0.333 | -5.04% |
| A (A@D) | 3 | 142 | +0.007 | [-0.194, +0.208] | 0.07 | 0.472 | -10.18% |
| B (B@D) | 1 | 320 | +0.084 | [-0.048, +0.216] | 1.26 | 0.105 | -6.54% |
| B (B@D) | 2 | 225 | +0.062 | [-0.088, +0.212] | 0.82 | 0.207 | -4.40% |
| B (B@D) | 3 | 158 | +0.025 | [-0.154, +0.204] | 0.28 | 0.390 | -1.29% |
| C (A@E) | 1 | 302 | +0.093 | [-0.124, +0.310] | 0.84 | 0.201 | -15.40% |
| C (A@E) | 2 | 204 | +0.127 | [-0.135, +0.390] | 0.96 | 0.170 | -7.47% |
| C (A@E) | 3 | 136 | +0.147 | [-0.175, +0.469] | 0.90 | 0.184 | -4.80% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (227/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (225/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (204/500)** · SD observada 1.90 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.019, t = 1.06
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.20

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 49685 en 453 partidos · cambios de lesiones registrados: 3184

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._