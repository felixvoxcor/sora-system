# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **245** · ventana E (24 h) **251**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 286 · capturados **245 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 286 · capturados **251 (88%)** · sin cuotas 28 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 178 | +0.028 | [-0.136, +0.192] | 0.34 | 0.368 | -7.96% |
| A (A@D) | 2 | 131 | +0.023 | [-0.178, +0.223] | 0.23 | 0.411 | -4.10% |
| A (A@D) | 3 | 84 | -0.060 | [-0.271, +0.152] | -0.56 | 0.712 | -9.51% |
| B (B@D) | 1 | 186 | +0.000 | [-0.165, +0.165] | 0.00 | 0.500 | -3.67% |
| B (B@D) | 2 | 131 | +0.023 | [-0.157, +0.203] | 0.25 | 0.401 | +0.38% |
| B (B@D) | 3 | 86 | -0.035 | [-0.228, +0.158] | -0.36 | 0.640 | +1.86% |
| C (A@E) | 1 | 188 | +0.181 | [-0.090, +0.452] | 1.32 | 0.095 | -24.90% |
| C (A@E) | 2 | 124 | +0.169 | [-0.156, +0.494] | 1.03 | 0.152 | -12.26% |
| C (A@E) | 3 | 83 | +0.108 | [-0.282, +0.499] | 0.55 | 0.291 | -3.50% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (131/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (131/500)** · SD observada 1.04 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (124/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.007, t = -0.34
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.04

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 29295 en 296 partidos · cambios de lesiones registrados: 2039

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._