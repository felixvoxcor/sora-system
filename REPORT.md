# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **249** · ventana E (24 h) **255**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 290 · capturados **249 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 290 · capturados **255 (88%)** · sin cuotas 28 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 181 | +0.022 | [-0.139, +0.183] | 0.27 | 0.394 | -7.35% |
| A (A@D) | 2 | 132 | +0.023 | [-0.176, +0.222] | 0.23 | 0.411 | -4.82% |
| A (A@D) | 3 | 85 | -0.059 | [-0.268, +0.150] | -0.56 | 0.712 | -10.57% |
| B (B@D) | 1 | 190 | +0.005 | [-0.156, +0.167] | 0.06 | 0.474 | -4.73% |
| B (B@D) | 2 | 133 | +0.023 | [-0.155, +0.200] | 0.25 | 0.401 | +0.26% |
| B (B@D) | 3 | 87 | -0.034 | [-0.225, +0.156] | -0.36 | 0.640 | +2.81% |
| C (A@E) | 1 | 190 | +0.179 | [-0.089, +0.447] | 1.32 | 0.095 | -24.69% |
| C (A@E) | 2 | 126 | +0.167 | [-0.154, +0.487] | 1.03 | 0.153 | -12.13% |
| C (A@E) | 3 | 84 | +0.095 | [-0.291, +0.482] | 0.49 | 0.313 | -4.65% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (132/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (133/500)** · SD observada 1.03 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (126/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.007, t = -0.34
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.000, t = 0.02

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 29347 en 296 partidos · cambios de lesiones registrados: 2054

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._