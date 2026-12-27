# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **426** · ventana E (24 h) **410**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 467 · capturados **426 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 467 · capturados **410 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 319 | +0.016 | [-0.111, +0.143] | 0.24 | 0.404 | -6.09% |
| A (A@D) | 2 | 236 | +0.038 | [-0.118, +0.194] | 0.48 | 0.315 | -4.66% |
| A (A@D) | 3 | 148 | +0.014 | [-0.181, +0.208] | 0.14 | 0.445 | -9.97% |
| B (B@D) | 1 | 332 | +0.093 | [-0.034, +0.221] | 1.44 | 0.076 | -5.38% |
| B (B@D) | 2 | 233 | +0.069 | [-0.077, +0.214] | 0.93 | 0.177 | -4.43% |
| B (B@D) | 3 | 164 | +0.030 | [-0.143, +0.204] | 0.35 | 0.365 | -2.58% |
| C (A@E) | 1 | 313 | +0.058 | [-0.161, +0.276] | 0.52 | 0.302 | -14.15% |
| C (A@E) | 2 | 210 | +0.110 | [-0.147, +0.366] | 0.84 | 0.200 | -8.31% |
| C (A@E) | 3 | 139 | +0.122 | [-0.194, +0.439] | 0.76 | 0.223 | -6.85% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (236/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (233/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (210/500)** · SD observada 1.88 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.020, t = 1.17
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.13

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 52723 en 478 partidos · cambios de lesiones registrados: 3336

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._