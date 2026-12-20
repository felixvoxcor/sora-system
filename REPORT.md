# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **371** · ventana E (24 h) **365**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 412 · capturados **371 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 412 · capturados **365 (89%)** · sin cuotas 40 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 274 | -0.026 | [-0.166, +0.115] | -0.36 | 0.640 | -7.34% |
| A (A@D) | 2 | 205 | +0.010 | [-0.160, +0.180] | 0.11 | 0.455 | -6.02% |
| A (A@D) | 3 | 130 | -0.046 | [-0.254, +0.162] | -0.44 | 0.669 | -12.14% |
| B (B@D) | 1 | 286 | +0.070 | [-0.066, +0.206] | 1.01 | 0.157 | -4.76% |
| B (B@D) | 2 | 200 | +0.075 | [-0.080, +0.230] | 0.95 | 0.171 | -2.00% |
| B (B@D) | 3 | 140 | +0.043 | [-0.137, +0.223] | 0.47 | 0.320 | +0.51% |
| C (A@E) | 1 | 275 | +0.105 | [-0.116, +0.327] | 0.94 | 0.175 | -17.46% |
| C (A@E) | 2 | 187 | +0.107 | [-0.155, +0.369] | 0.81 | 0.211 | -10.17% |
| C (A@E) | 3 | 125 | +0.120 | [-0.192, +0.432] | 0.76 | 0.224 | -7.01% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (205/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (200/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (187/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.012, t = 0.64
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.005, t = 0.25

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 45053 en 419 partidos · cambios de lesiones registrados: 2927

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._