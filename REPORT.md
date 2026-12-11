# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **313** · ventana E (24 h) **314**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 354 · capturados **313 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 354 · capturados **314 (89%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 228 | -0.004 | [-0.141, +0.132] | -0.06 | 0.525 | -8.91% |
| A (A@D) | 2 | 168 | -0.012 | [-0.180, +0.156] | -0.14 | 0.555 | -7.09% |
| A (A@D) | 3 | 109 | -0.147 | [-0.324, +0.030] | -1.65 | 0.949 | -12.88% |
| B (B@D) | 1 | 241 | -0.029 | [-0.163, +0.105] | -0.43 | 0.665 | -7.62% |
| B (B@D) | 2 | 167 | -0.030 | [-0.178, +0.119] | -0.40 | 0.654 | -4.37% |
| B (B@D) | 3 | 115 | -0.078 | [-0.235, +0.079] | -0.99 | 0.837 | -4.19% |
| C (A@E) | 1 | 233 | +0.176 | [-0.062, +0.414] | 1.46 | 0.073 | -23.82% |
| C (A@E) | 2 | 161 | +0.161 | [-0.117, +0.440] | 1.14 | 0.127 | -14.61% |
| C (A@E) | 3 | 105 | +0.124 | [-0.210, +0.458] | 0.74 | 0.232 | -11.02% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (168/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (167/500)** · SD observada 0.97 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (161/500)** · SD observada 1.79 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.015, t = -0.79
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.003, t = -0.14

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 37215 en 356 partidos · cambios de lesiones registrados: 2449

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._