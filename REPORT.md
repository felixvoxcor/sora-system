# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **339** · ventana E (24 h) **337**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 380 · capturados **339 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 380 · capturados **337 (89%)** · sin cuotas 36 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 247 | +0.004 | [-0.130, +0.138] | 0.06 | 0.476 | -8.91% |
| A (A@D) | 2 | 185 | +0.005 | [-0.159, +0.169] | 0.07 | 0.474 | -6.27% |
| A (A@D) | 3 | 119 | -0.084 | [-0.268, +0.100] | -0.90 | 0.816 | -12.12% |
| B (B@D) | 1 | 259 | -0.004 | [-0.135, +0.127] | -0.06 | 0.523 | -6.66% |
| B (B@D) | 2 | 180 | -0.017 | [-0.156, +0.123] | -0.24 | 0.593 | -2.79% |
| B (B@D) | 3 | 126 | -0.063 | [-0.209, +0.082] | -0.86 | 0.805 | -1.91% |
| C (A@E) | 1 | 251 | +0.163 | [-0.063, +0.390] | 1.42 | 0.078 | -21.74% |
| C (A@E) | 2 | 174 | +0.161 | [-0.106, +0.428] | 1.19 | 0.118 | -13.38% |
| C (A@E) | 3 | 115 | +0.157 | [-0.163, +0.476] | 0.97 | 0.167 | -8.90% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (185/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (180/500)** · SD observada 0.95 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (174/500)** · SD observada 1.79 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.003, t = -0.19
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.008, t = -0.44

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 40564 en 383 partidos · cambios de lesiones registrados: 2628

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._