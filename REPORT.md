# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **327** · ventana E (24 h) **326**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 368 · capturados **327 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 368 · capturados **326 (89%)** · sin cuotas 35 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 237 | +0.013 | [-0.123, +0.148] | 0.18 | 0.427 | -9.14% |
| A (A@D) | 2 | 176 | +0.011 | [-0.155, +0.178] | 0.13 | 0.447 | -6.97% |
| A (A@D) | 3 | 113 | -0.106 | [-0.292, +0.079] | -1.14 | 0.871 | -14.28% |
| B (B@D) | 1 | 249 | -0.020 | [-0.151, +0.110] | -0.30 | 0.619 | -9.04% |
| B (B@D) | 2 | 173 | -0.017 | [-0.162, +0.127] | -0.24 | 0.594 | -6.61% |
| B (B@D) | 3 | 120 | -0.058 | [-0.211, +0.094] | -0.76 | 0.775 | -6.63% |
| C (A@E) | 1 | 242 | +0.169 | [-0.060, +0.399] | 1.45 | 0.074 | -22.73% |
| C (A@E) | 2 | 165 | +0.170 | [-0.103, +0.442] | 1.23 | 0.110 | -14.37% |
| C (A@E) | 3 | 108 | +0.139 | [-0.186, +0.464] | 0.85 | 0.200 | -11.73% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (176/500)** · SD observada 1.12 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (173/500)** · SD observada 0.96 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (165/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.005, t = -0.29
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.007, t = -0.40

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 39266 en 372 partidos · cambios de lesiones registrados: 2541

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._