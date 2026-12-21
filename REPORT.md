# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **379** · ventana E (24 h) **370**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 420 · capturados **379 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 420 · capturados **370 (88%)** · sin cuotas 43 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 281 | -0.021 | [-0.159, +0.116] | -0.31 | 0.620 | -6.25% |
| A (A@D) | 2 | 209 | +0.014 | [-0.153, +0.182] | 0.17 | 0.433 | -5.08% |
| A (A@D) | 3 | 132 | -0.038 | [-0.243, +0.168] | -0.36 | 0.642 | -10.62% |
| B (B@D) | 1 | 292 | +0.075 | [-0.059, +0.209] | 1.11 | 0.135 | -4.79% |
| B (B@D) | 2 | 203 | +0.079 | [-0.075, +0.232] | 1.01 | 0.156 | -1.61% |
| B (B@D) | 3 | 142 | +0.042 | [-0.137, +0.221] | 0.47 | 0.321 | +1.73% |
| C (A@E) | 1 | 280 | +0.093 | [-0.127, +0.313] | 0.83 | 0.203 | -16.88% |
| C (A@E) | 2 | 189 | +0.085 | [-0.178, +0.347] | 0.64 | 0.263 | -9.09% |
| C (A@E) | 3 | 127 | +0.087 | [-0.227, +0.400] | 0.55 | 0.293 | -5.45% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (209/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (203/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (189/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.014, t = 0.78
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.24

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 46192 en 427 partidos · cambios de lesiones registrados: 2983

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._