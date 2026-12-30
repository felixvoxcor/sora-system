# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **444** · ventana E (24 h) **428**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 485 · capturados **444 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 485 · capturados **428 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 332 | +0.018 | [-0.106, +0.142] | 0.29 | 0.387 | -4.59% |
| A (A@D) | 2 | 246 | +0.037 | [-0.115, +0.188] | 0.48 | 0.317 | -2.34% |
| A (A@D) | 3 | 155 | +0.013 | [-0.177, +0.203] | 0.13 | 0.447 | -7.91% |
| B (B@D) | 1 | 345 | +0.093 | [-0.033, +0.218] | 1.45 | 0.074 | -5.09% |
| B (B@D) | 2 | 241 | +0.075 | [-0.070, +0.220] | 1.02 | 0.155 | -3.67% |
| B (B@D) | 3 | 171 | +0.023 | [-0.147, +0.194] | 0.27 | 0.393 | -2.10% |
| C (A@E) | 1 | 323 | +0.050 | [-0.166, +0.265] | 0.45 | 0.325 | -12.67% |
| C (A@E) | 2 | 219 | +0.100 | [-0.152, +0.353] | 0.78 | 0.217 | -6.85% |
| C (A@E) | 3 | 148 | +0.108 | [-0.202, +0.418] | 0.69 | 0.246 | -4.78% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (246/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (241/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (219/500)** · SD observada 1.90 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 0.99
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.15

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 54477 en 495 partidos · cambios de lesiones registrados: 3469

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._