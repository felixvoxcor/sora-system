# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **382** · ventana E (24 h) **373**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 423 · capturados **382 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 423 · capturados **373 (88%)** · sin cuotas 43 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 283 | -0.011 | [-0.149, +0.128] | -0.15 | 0.560 | -6.91% |
| A (A@D) | 2 | 210 | +0.029 | [-0.140, +0.197] | 0.33 | 0.369 | -5.53% |
| A (A@D) | 3 | 133 | -0.015 | [-0.224, +0.194] | -0.14 | 0.556 | -11.29% |
| B (B@D) | 1 | 295 | +0.068 | [-0.071, +0.206] | 0.96 | 0.168 | -5.76% |
| B (B@D) | 2 | 206 | +0.068 | [-0.093, +0.229] | 0.83 | 0.204 | -3.04% |
| B (B@D) | 3 | 145 | +0.028 | [-0.165, +0.220] | 0.28 | 0.389 | -0.37% |
| C (A@E) | 1 | 283 | +0.092 | [-0.128, +0.311] | 0.82 | 0.205 | -17.76% |
| C (A@E) | 2 | 191 | +0.084 | [-0.180, +0.347] | 0.63 | 0.266 | -10.04% |
| C (A@E) | 3 | 128 | +0.109 | [-0.205, +0.424] | 0.69 | 0.246 | -6.18% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (210/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (206/500)** · SD observada 1.18 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo C (A@E): **EN CURSO (191/500)** · SD observada 1.85 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.017, t = 0.93
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.003, t = 0.17

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 46223 en 429 partidos · cambios de lesiones registrados: 2984

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._