# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **354** · ventana E (24 h) **350**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 395 · capturados **354 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 395 · capturados **350 (89%)** · sin cuotas 38 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 261 | +0.000 | [-0.141, +0.141] | 0.00 | 0.500 | -8.65% |
| A (A@D) | 2 | 195 | +0.015 | [-0.159, +0.190] | 0.17 | 0.431 | -7.17% |
| A (A@D) | 3 | 124 | -0.032 | [-0.245, +0.180] | -0.30 | 0.618 | -12.61% |
| B (B@D) | 1 | 271 | +0.033 | [-0.105, +0.171] | 0.47 | 0.318 | -5.86% |
| B (B@D) | 2 | 189 | +0.021 | [-0.133, +0.176] | 0.27 | 0.394 | -2.36% |
| B (B@D) | 3 | 131 | -0.015 | [-0.196, +0.165] | -0.17 | 0.566 | -1.33% |
| C (A@E) | 1 | 263 | +0.156 | [-0.066, +0.378] | 1.38 | 0.084 | -20.23% |
| C (A@E) | 2 | 180 | +0.144 | [-0.115, +0.404] | 1.10 | 0.137 | -13.04% |
| C (A@E) | 3 | 120 | +0.133 | [-0.176, +0.442] | 0.85 | 0.197 | -9.48% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (195/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (189/500)** · SD observada 1.08 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (180/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.23 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.012, t = 0.63
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.012, t = -0.65

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 42545 en 399 partidos · cambios de lesiones registrados: 2721

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._