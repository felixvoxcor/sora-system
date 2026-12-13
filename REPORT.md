# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **320** · ventana E (24 h) **321**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 361 · capturados **320 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 361 · capturados **321 (89%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 232 | -0.004 | [-0.139, +0.130] | -0.06 | 0.525 | -8.82% |
| A (A@D) | 2 | 172 | -0.012 | [-0.176, +0.153] | -0.14 | 0.555 | -7.02% |
| A (A@D) | 3 | 110 | -0.145 | [-0.321, +0.030] | -1.65 | 0.949 | -13.67% |
| B (B@D) | 1 | 245 | -0.024 | [-0.157, +0.108] | -0.36 | 0.642 | -7.56% |
| B (B@D) | 2 | 170 | -0.024 | [-0.170, +0.123] | -0.32 | 0.624 | -4.96% |
| B (B@D) | 3 | 117 | -0.068 | [-0.224, +0.087] | -0.87 | 0.807 | -4.24% |
| C (A@E) | 1 | 237 | +0.169 | [-0.065, +0.403] | 1.42 | 0.078 | -22.69% |
| C (A@E) | 2 | 163 | +0.160 | [-0.116, +0.435] | 1.14 | 0.127 | -14.49% |
| C (A@E) | 3 | 106 | +0.123 | [-0.208, +0.453] | 0.74 | 0.232 | -11.86% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (172/500)** · SD observada 1.09 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (170/500)** · SD observada 0.97 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (163/500)** · SD observada 1.78 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.014, t = -0.78
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.04

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 38646 en 370 partidos · cambios de lesiones registrados: 2510

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._