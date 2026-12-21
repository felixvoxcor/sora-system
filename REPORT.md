# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **381** · ventana E (24 h) **372**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 422 · capturados **381 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 422 · capturados **372 (88%)** · sin cuotas 43 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 283 | -0.011 | [-0.149, +0.128] | -0.15 | 0.560 | -6.91% |
| A (A@D) | 2 | 210 | +0.029 | [-0.140, +0.197] | 0.33 | 0.369 | -5.53% |
| A (A@D) | 3 | 133 | -0.015 | [-0.224, +0.194] | -0.14 | 0.556 | -11.29% |
| B (B@D) | 1 | 294 | +0.085 | [-0.050, +0.220] | 1.24 | 0.107 | -5.44% |
| B (B@D) | 2 | 205 | +0.093 | [-0.062, +0.247] | 1.18 | 0.119 | -2.57% |
| B (B@D) | 3 | 144 | +0.062 | [-0.118, +0.243] | 0.68 | 0.248 | +0.32% |
| C (A@E) | 1 | 282 | +0.103 | [-0.116, +0.322] | 0.92 | 0.178 | -17.47% |
| C (A@E) | 2 | 190 | +0.100 | [-0.163, +0.363] | 0.75 | 0.227 | -9.56% |
| C (A@E) | 3 | 128 | +0.109 | [-0.205, +0.424] | 0.69 | 0.246 | -6.18% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (210/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (205/500)** · SD observada 1.12 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (190/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.017, t = 0.94
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.007, t = 0.36

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 46204 en 428 partidos · cambios de lesiones registrados: 2983

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._