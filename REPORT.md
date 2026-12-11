# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **303** · ventana E (24 h) **304**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 344 · capturados **303 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 344 · capturados **304 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 219 | -0.009 | [-0.151, +0.132] | -0.13 | 0.551 | -7.72% |
| A (A@D) | 2 | 160 | -0.019 | [-0.194, +0.157] | -0.21 | 0.583 | -5.95% |
| A (A@D) | 3 | 104 | -0.144 | [-0.329, +0.040] | -1.55 | 0.938 | -10.48% |
| B (B@D) | 1 | 232 | -0.026 | [-0.165, +0.113] | -0.37 | 0.643 | -7.31% |
| B (B@D) | 2 | 160 | -0.031 | [-0.185, +0.123] | -0.40 | 0.655 | -3.72% |
| B (B@D) | 3 | 109 | -0.083 | [-0.246, +0.081] | -1.00 | 0.840 | -2.40% |
| C (A@E) | 1 | 225 | +0.173 | [-0.072, +0.419] | 1.39 | 0.083 | -22.81% |
| C (A@E) | 2 | 154 | +0.156 | [-0.135, +0.447] | 1.06 | 0.146 | -12.00% |
| C (A@E) | 3 | 100 | +0.130 | [-0.220, +0.480] | 0.74 | 0.231 | -6.57% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (160/500)** · SD observada 1.12 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (160/500)** · SD observada 0.99 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (154/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.015, t = -0.81
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.05

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 37185 en 356 partidos · cambios de lesiones registrados: 2437

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._