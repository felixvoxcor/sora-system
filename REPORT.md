# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **397** · ventana E (24 h) **385**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 438 · capturados **397 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 438 · capturados **385 (88%)** · sin cuotas 46 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 295 | +0.000 | [-0.135, +0.135] | 0.00 | 0.500 | -6.79% |
| A (A@D) | 2 | 221 | +0.036 | [-0.128, +0.200] | 0.44 | 0.332 | -5.02% |
| A (A@D) | 3 | 139 | +0.014 | [-0.191, +0.219] | 0.14 | 0.445 | -10.97% |
| B (B@D) | 1 | 308 | +0.088 | [-0.048, +0.224] | 1.27 | 0.103 | -6.00% |
| B (B@D) | 2 | 216 | +0.069 | [-0.086, +0.225] | 0.88 | 0.189 | -3.96% |
| B (B@D) | 3 | 153 | +0.039 | [-0.145, +0.223] | 0.42 | 0.337 | -0.55% |
| C (A@E) | 1 | 292 | +0.092 | [-0.128, +0.313] | 0.82 | 0.205 | -16.41% |
| C (A@E) | 2 | 198 | +0.116 | [-0.149, +0.381] | 0.86 | 0.194 | -8.48% |
| C (A@E) | 3 | 133 | +0.143 | [-0.178, +0.464] | 0.88 | 0.190 | -5.48% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (221/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (216/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (198/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.020, t = 1.12
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.22

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 48632 en 453 partidos · cambios de lesiones registrados: 3121

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._