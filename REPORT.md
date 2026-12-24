# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **404** · ventana E (24 h) **391**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 445 · capturados **404 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 445 · capturados **391 (88%)** · sin cuotas 47 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 301 | +0.003 | [-0.130, +0.136] | 0.05 | 0.480 | -7.37% |
| A (A@D) | 2 | 224 | +0.040 | [-0.123, +0.203] | 0.49 | 0.314 | -5.45% |
| A (A@D) | 3 | 141 | +0.007 | [-0.195, +0.210] | 0.07 | 0.472 | -10.90% |
| B (B@D) | 1 | 315 | +0.092 | [-0.042, +0.226] | 1.36 | 0.088 | -6.26% |
| B (B@D) | 2 | 221 | +0.068 | [-0.084, +0.220] | 0.88 | 0.190 | -3.54% |
| B (B@D) | 3 | 155 | +0.032 | [-0.150, +0.214] | 0.35 | 0.363 | -0.62% |
| C (A@E) | 1 | 296 | +0.084 | [-0.134, +0.303] | 0.76 | 0.224 | -16.25% |
| C (A@E) | 2 | 201 | +0.104 | [-0.158, +0.367] | 0.78 | 0.217 | -8.90% |
| C (A@E) | 3 | 135 | +0.119 | [-0.201, +0.438] | 0.73 | 0.232 | -5.47% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (224/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (221/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (201/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.019, t = 1.05
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.005, t = 0.25

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 49683 en 453 partidos · cambios de lesiones registrados: 3183

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._