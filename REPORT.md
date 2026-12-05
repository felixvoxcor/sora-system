# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **285** · ventana E (24 h) **286**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 326 · capturados **285 (87%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 326 · capturados **286 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 206 | +0.015 | [-0.134, +0.163] | 0.19 | 0.423 | -7.52% |
| A (A@D) | 2 | 149 | +0.013 | [-0.172, +0.199] | 0.14 | 0.443 | -5.48% |
| A (A@D) | 3 | 95 | -0.105 | [-0.301, +0.091] | -1.07 | 0.856 | -8.09% |
| B (B@D) | 1 | 217 | -0.023 | [-0.169, +0.123] | -0.31 | 0.622 | -7.95% |
| B (B@D) | 2 | 151 | -0.020 | [-0.181, +0.141] | -0.24 | 0.596 | -4.32% |
| B (B@D) | 3 | 101 | -0.069 | [-0.242, +0.103] | -0.80 | 0.786 | -2.29% |
| C (A@E) | 1 | 212 | +0.208 | [-0.047, +0.462] | 1.61 | 0.055 | -22.59% |
| C (A@E) | 2 | 142 | +0.211 | [-0.092, +0.515] | 1.38 | 0.085 | -11.30% |
| C (A@E) | 3 | 94 | +0.191 | [-0.173, +0.556] | 1.04 | 0.150 | -4.64% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (149/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (151/500)** · SD observada 1.00 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (142/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.011, t = -0.56
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.004, t = -0.20

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 33215 en 329 partidos · cambios de lesiones registrados: 2294

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._