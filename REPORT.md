# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **252** · ventana E (24 h) **258**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 293 · capturados **252 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 293 · capturados **258 (88%)** · sin cuotas 28 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 184 | +0.016 | [-0.143, +0.175] | 0.20 | 0.420 | -7.80% |
| A (A@D) | 2 | 134 | +0.015 | [-0.182, +0.211] | 0.15 | 0.440 | -4.79% |
| A (A@D) | 3 | 86 | -0.070 | [-0.277, +0.138] | -0.67 | 0.747 | -11.61% |
| B (B@D) | 1 | 192 | +0.000 | [-0.160, +0.160] | 0.00 | 0.500 | -5.72% |
| B (B@D) | 2 | 134 | +0.022 | [-0.154, +0.198] | 0.25 | 0.401 | -0.49% |
| B (B@D) | 3 | 88 | -0.034 | [-0.223, +0.154] | -0.36 | 0.640 | +1.64% |
| C (A@E) | 1 | 192 | +0.172 | [-0.095, +0.438] | 1.27 | 0.102 | -24.48% |
| C (A@E) | 2 | 128 | +0.156 | [-0.161, +0.474] | 0.97 | 0.166 | -12.02% |
| C (A@E) | 3 | 85 | +0.106 | [-0.277, +0.488] | 0.55 | 0.292 | -3.53% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (134/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (134/500)** · SD observada 1.03 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (128/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.008, t = -0.40
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.06

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 29360 en 296 partidos · cambios de lesiones registrados: 2057

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._