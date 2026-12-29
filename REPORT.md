# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **440** · ventana E (24 h) **424**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 481 · capturados **440 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 481 · capturados **424 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 330 | +0.018 | [-0.106, +0.143] | 0.29 | 0.387 | -4.60% |
| A (A@D) | 2 | 245 | +0.037 | [-0.115, +0.189] | 0.48 | 0.317 | -2.73% |
| A (A@D) | 3 | 155 | +0.013 | [-0.177, +0.203] | 0.13 | 0.447 | -7.91% |
| B (B@D) | 1 | 342 | +0.094 | [-0.033, +0.220] | 1.45 | 0.074 | -5.39% |
| B (B@D) | 2 | 239 | +0.075 | [-0.071, +0.221] | 1.02 | 0.155 | -3.66% |
| B (B@D) | 3 | 169 | +0.024 | [-0.148, +0.196] | 0.27 | 0.393 | -2.07% |
| C (A@E) | 1 | 320 | +0.037 | [-0.178, +0.253] | 0.34 | 0.366 | -13.03% |
| C (A@E) | 2 | 217 | +0.078 | [-0.175, +0.331] | 0.61 | 0.271 | -6.85% |
| C (A@E) | 3 | 146 | +0.075 | [-0.235, +0.386] | 0.48 | 0.316 | -4.75% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (245/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (239/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (217/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 0.99
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.15

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 53441 en 491 partidos · cambios de lesiones registrados: 3416

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._