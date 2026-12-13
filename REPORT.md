# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **316** · ventana E (24 h) **317**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 357 · capturados **316 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 357 · capturados **317 (89%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 231 | -0.004 | [-0.139, +0.131] | -0.06 | 0.525 | -8.43% |
| A (A@D) | 2 | 171 | -0.012 | [-0.177, +0.154] | -0.14 | 0.555 | -6.48% |
| A (A@D) | 3 | 110 | -0.145 | [-0.321, +0.030] | -1.65 | 0.949 | -13.67% |
| B (B@D) | 1 | 244 | -0.029 | [-0.161, +0.104] | -0.43 | 0.665 | -7.18% |
| B (B@D) | 2 | 169 | -0.030 | [-0.176, +0.117] | -0.40 | 0.654 | -4.40% |
| B (B@D) | 3 | 116 | -0.078 | [-0.233, +0.078] | -0.99 | 0.837 | -3.41% |
| C (A@E) | 1 | 236 | +0.169 | [-0.066, +0.405] | 1.42 | 0.078 | -23.17% |
| C (A@E) | 2 | 163 | +0.160 | [-0.116, +0.435] | 1.14 | 0.127 | -14.49% |
| C (A@E) | 3 | 106 | +0.123 | [-0.208, +0.453] | 0.74 | 0.232 | -11.86% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (171/500)** · SD observada 1.10 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (169/500)** · SD observada 0.97 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (163/500)** · SD observada 1.78 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.015, t = -0.79
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.003, t = -0.14

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 38518 en 370 partidos · cambios de lesiones registrados: 2500

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._