# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **462** · ventana E (24 h) **442**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 503 · capturados **462 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 503 · capturados **442 (88%)** · sin cuotas 54 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 347 | +0.012 | [-0.109, +0.132] | 0.19 | 0.426 | -6.54% |
| A (A@D) | 2 | 256 | +0.035 | [-0.113, +0.183] | 0.47 | 0.320 | -3.95% |
| A (A@D) | 3 | 163 | -0.006 | [-0.189, +0.177] | -0.07 | 0.526 | -10.11% |
| B (B@D) | 1 | 358 | +0.081 | [-0.043, +0.205] | 1.29 | 0.099 | -5.91% |
| B (B@D) | 2 | 252 | +0.052 | [-0.091, +0.194] | 0.71 | 0.238 | -4.87% |
| B (B@D) | 3 | 179 | -0.006 | [-0.171, +0.160] | -0.07 | 0.526 | -3.29% |
| C (A@E) | 1 | 335 | +0.039 | [-0.170, +0.247] | 0.37 | 0.357 | -13.52% |
| C (A@E) | 2 | 226 | +0.075 | [-0.171, +0.321] | 0.60 | 0.274 | -8.07% |
| C (A@E) | 3 | 153 | +0.072 | [-0.230, +0.374] | 0.47 | 0.319 | -6.65% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (256/500)** · SD observada 1.20 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (252/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (226/500)** · SD observada 1.88 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.97
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.000, t = -0.00

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 56212 en 508 partidos · cambios de lesiones registrados: 3586

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._