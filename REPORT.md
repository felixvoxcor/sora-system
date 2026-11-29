# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **241** · ventana E (24 h) **247**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 282 · capturados **241 (85%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 282 · capturados **247 (88%)** · sin cuotas 28 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 175 | +0.034 | [-0.132, +0.200] | 0.41 | 0.342 | -8.59% |
| A (A@D) | 2 | 128 | +0.031 | [-0.173, +0.236] | 0.30 | 0.382 | -4.86% |
| A (A@D) | 3 | 81 | -0.049 | [-0.267, +0.169] | -0.45 | 0.673 | -10.91% |
| B (B@D) | 1 | 183 | +0.005 | [-0.162, +0.173] | 0.06 | 0.474 | -5.24% |
| B (B@D) | 2 | 128 | +0.031 | [-0.152, +0.215] | 0.34 | 0.368 | -1.76% |
| B (B@D) | 3 | 83 | -0.024 | [-0.223, +0.175] | -0.24 | 0.595 | -1.39% |
| C (A@E) | 1 | 186 | +0.199 | [-0.073, +0.471] | 1.44 | 0.076 | -25.10% |
| C (A@E) | 2 | 122 | +0.197 | [-0.131, +0.525] | 1.19 | 0.119 | -12.36% |
| C (A@E) | 3 | 81 | +0.148 | [-0.248, +0.544] | 0.75 | 0.229 | -3.44% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (128/500)** · SD observada 1.17 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (128/500)** · SD observada 1.05 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (122/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.006, t = -0.26
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.000, t = -0.02

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 28206 en 291 partidos · cambios de lesiones registrados: 1992

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._