# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **424** · ventana E (24 h) **408**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 465 · capturados **424 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 465 · capturados **408 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 317 | +0.016 | [-0.112, +0.144] | 0.24 | 0.404 | -6.09% |
| A (A@D) | 2 | 234 | +0.038 | [-0.119, +0.196] | 0.48 | 0.315 | -4.64% |
| A (A@D) | 3 | 146 | +0.014 | [-0.183, +0.211] | 0.14 | 0.445 | -10.02% |
| B (B@D) | 1 | 330 | +0.094 | [-0.035, +0.223] | 1.44 | 0.076 | -4.81% |
| B (B@D) | 2 | 231 | +0.069 | [-0.078, +0.216] | 0.93 | 0.177 | -3.60% |
| B (B@D) | 3 | 162 | +0.031 | [-0.145, +0.207] | 0.35 | 0.365 | -1.37% |
| C (A@E) | 1 | 311 | +0.090 | [-0.122, +0.302] | 0.84 | 0.202 | -14.19% |
| C (A@E) | 2 | 209 | +0.115 | [-0.142, +0.372] | 0.88 | 0.190 | -7.88% |
| C (A@E) | 3 | 138 | +0.130 | [-0.188, +0.449] | 0.81 | 0.210 | -6.18% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (234/500)** · SD observada 1.22 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (231/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (209/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.021, t = 1.19
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.13

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 51567 en 478 partidos · cambios de lesiones registrados: 3292

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._