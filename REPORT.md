# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **364** · ventana E (24 h) **359**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 405 · capturados **364 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 405 · capturados **359 (89%)** · sin cuotas 39 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 270 | -0.026 | [-0.168, +0.116] | -0.36 | 0.640 | -6.69% |
| A (A@D) | 2 | 201 | +0.010 | [-0.163, +0.183] | 0.11 | 0.455 | -5.12% |
| A (A@D) | 3 | 128 | -0.047 | [-0.258, +0.165] | -0.44 | 0.669 | -10.76% |
| B (B@D) | 1 | 280 | +0.068 | [-0.071, +0.207] | 0.96 | 0.168 | -4.77% |
| B (B@D) | 2 | 197 | +0.071 | [-0.086, +0.228] | 0.89 | 0.187 | -1.45% |
| B (B@D) | 3 | 138 | +0.036 | [-0.146, +0.219] | 0.39 | 0.348 | +0.62% |
| C (A@E) | 1 | 270 | +0.107 | [-0.117, +0.332] | 0.94 | 0.173 | -18.05% |
| C (A@E) | 2 | 184 | +0.114 | [-0.150, +0.379] | 0.85 | 0.198 | -10.76% |
| C (A@E) | 3 | 123 | +0.122 | [-0.192, +0.436] | 0.77 | 0.222 | -7.02% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (201/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (197/500)** · SD observada 1.12 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (184/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.011, t = 0.60
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.003, t = 0.18

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 44576 en 413 partidos · cambios de lesiones registrados: 2858

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._