# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **346** · ventana E (24 h) **343**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 387 · capturados **346 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 387 · capturados **343 (89%)** · sin cuotas 37 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 253 | -0.012 | [-0.145, +0.121] | -0.18 | 0.570 | -10.29% |
| A (A@D) | 2 | 190 | -0.011 | [-0.173, +0.152] | -0.13 | 0.551 | -7.71% |
| A (A@D) | 3 | 121 | -0.074 | [-0.256, +0.107] | -0.81 | 0.790 | -13.57% |
| B (B@D) | 1 | 264 | +0.015 | [-0.116, +0.146] | 0.23 | 0.410 | -6.27% |
| B (B@D) | 2 | 182 | -0.005 | [-0.144, +0.133] | -0.08 | 0.531 | -2.82% |
| B (B@D) | 3 | 127 | -0.055 | [-0.201, +0.090] | -0.75 | 0.772 | -1.20% |
| C (A@E) | 1 | 256 | +0.180 | [-0.047, +0.406] | 1.56 | 0.060 | -21.76% |
| C (A@E) | 2 | 177 | +0.158 | [-0.105, +0.421] | 1.19 | 0.118 | -13.77% |
| C (A@E) | 3 | 118 | +0.153 | [-0.160, +0.465] | 0.97 | 0.168 | -9.60% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (190/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (182/500)** · SD observada 0.95 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (177/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.006, t = -0.35
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.003, t = -0.17

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 42517 en 398 partidos · cambios de lesiones registrados: 2721

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._