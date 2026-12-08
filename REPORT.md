# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **297** · ventana E (24 h) **298**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 338 · capturados **297 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 338 · capturados **298 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 213 | +0.000 | [-0.145, +0.145] | 0.00 | 0.500 | -7.84% |
| A (A@D) | 2 | 154 | -0.006 | [-0.188, +0.175] | -0.07 | 0.528 | -6.04% |
| A (A@D) | 3 | 98 | -0.133 | [-0.327, +0.062] | -1.35 | 0.911 | -10.90% |
| B (B@D) | 1 | 227 | -0.018 | [-0.159, +0.124] | -0.25 | 0.597 | -6.98% |
| B (B@D) | 2 | 158 | -0.025 | [-0.181, +0.130] | -0.32 | 0.626 | -3.74% |
| B (B@D) | 3 | 107 | -0.075 | [-0.241, +0.091] | -0.89 | 0.813 | -2.40% |
| C (A@E) | 1 | 219 | +0.201 | [-0.050, +0.451] | 1.58 | 0.058 | -23.33% |
| C (A@E) | 2 | 148 | +0.196 | [-0.103, +0.495] | 1.30 | 0.099 | -12.32% |
| C (A@E) | 3 | 97 | +0.134 | [-0.225, +0.493] | 0.74 | 0.230 | -7.59% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (154/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (158/500)** · SD observada 0.99 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (148/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.014, t = -0.72
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.000, t = 0.01

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 35073 en 342 partidos · cambios de lesiones registrados: 2372

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._