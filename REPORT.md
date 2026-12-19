# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **370** · ventana E (24 h) **365**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 411 · capturados **370 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 411 · capturados **365 (89%)** · sin cuotas 39 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 273 | -0.026 | [-0.166, +0.115] | -0.36 | 0.640 | -7.00% |
| A (A@D) | 2 | 204 | +0.010 | [-0.161, +0.180] | 0.11 | 0.455 | -5.56% |
| A (A@D) | 3 | 129 | -0.047 | [-0.256, +0.163] | -0.44 | 0.669 | -11.46% |
| B (B@D) | 1 | 285 | +0.070 | [-0.067, +0.207] | 1.01 | 0.157 | -4.43% |
| B (B@D) | 2 | 199 | +0.075 | [-0.080, +0.231] | 0.95 | 0.171 | -1.51% |
| B (B@D) | 3 | 139 | +0.043 | [-0.138, +0.225] | 0.47 | 0.320 | +1.23% |
| C (A@E) | 1 | 275 | +0.105 | [-0.116, +0.327] | 0.94 | 0.175 | -17.46% |
| C (A@E) | 2 | 187 | +0.107 | [-0.155, +0.369] | 0.81 | 0.211 | -10.17% |
| C (A@E) | 3 | 125 | +0.120 | [-0.192, +0.432] | 0.76 | 0.224 | -7.01% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (204/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (199/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (187/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.012, t = 0.63
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.005, t = 0.25

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 44664 en 415 partidos · cambios de lesiones registrados: 2885

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._