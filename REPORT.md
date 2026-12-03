# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **281** · ventana E (24 h) **282**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 322 · capturados **281 (87%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 322 · capturados **282 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 203 | +0.015 | [-0.136, +0.165] | 0.19 | 0.423 | -7.05% |
| A (A@D) | 2 | 147 | +0.014 | [-0.174, +0.201] | 0.14 | 0.443 | -5.44% |
| A (A@D) | 3 | 93 | -0.108 | [-0.308, +0.093] | -1.07 | 0.856 | -8.09% |
| B (B@D) | 1 | 213 | -0.023 | [-0.172, +0.125] | -0.31 | 0.622 | -7.08% |
| B (B@D) | 2 | 147 | -0.020 | [-0.186, +0.145] | -0.24 | 0.596 | -2.96% |
| B (B@D) | 3 | 97 | -0.072 | [-0.252, +0.108] | -0.80 | 0.786 | -0.16% |
| C (A@E) | 1 | 210 | +0.205 | [-0.052, +0.461] | 1.57 | 0.059 | -22.75% |
| C (A@E) | 2 | 140 | +0.207 | [-0.100, +0.515] | 1.33 | 0.093 | -11.38% |
| C (A@E) | 3 | 92 | +0.185 | [-0.187, +0.557] | 0.99 | 0.163 | -4.60% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (147/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (147/500)** · SD observada 1.02 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (140/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.011, t = -0.55
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.004, t = -0.20

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 32593 en 325 partidos · cambios de lesiones registrados: 2274

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._