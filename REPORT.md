# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **244** · ventana E (24 h) **250**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 285 · capturados **244 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 285 · capturados **250 (88%)** · sin cuotas 28 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 177 | +0.028 | [-0.136, +0.193] | 0.34 | 0.368 | -7.44% |
| A (A@D) | 2 | 130 | +0.023 | [-0.179, +0.225] | 0.23 | 0.411 | -3.36% |
| A (A@D) | 3 | 83 | -0.060 | [-0.274, +0.154] | -0.56 | 0.712 | -8.42% |
| B (B@D) | 1 | 186 | +0.000 | [-0.165, +0.165] | 0.00 | 0.500 | -3.67% |
| B (B@D) | 2 | 131 | +0.023 | [-0.157, +0.203] | 0.25 | 0.401 | +0.38% |
| B (B@D) | 3 | 86 | -0.035 | [-0.228, +0.158] | -0.36 | 0.640 | +1.86% |
| C (A@E) | 1 | 187 | +0.193 | [-0.079, +0.464] | 1.40 | 0.081 | -24.50% |
| C (A@E) | 2 | 123 | +0.187 | [-0.139, +0.513] | 1.14 | 0.129 | -11.54% |
| C (A@E) | 3 | 82 | +0.134 | [-0.258, +0.526] | 0.68 | 0.249 | -2.33% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (130/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (131/500)** · SD observada 1.04 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (123/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.008, t = -0.35
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 28323 en 296 partidos · cambios de lesiones registrados: 2002

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._