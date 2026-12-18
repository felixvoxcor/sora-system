# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **358** · ventana E (24 h) **353**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 399 · capturados **358 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 399 · capturados **353 (88%)** · sin cuotas 39 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 265 | -0.008 | [-0.150, +0.134] | -0.10 | 0.542 | -8.60% |
| A (A@D) | 2 | 198 | +0.025 | [-0.147, +0.198] | 0.29 | 0.387 | -6.66% |
| A (A@D) | 3 | 126 | -0.024 | [-0.234, +0.186] | -0.22 | 0.589 | -12.50% |
| B (B@D) | 1 | 275 | +0.055 | [-0.085, +0.194] | 0.77 | 0.221 | -5.15% |
| B (B@D) | 2 | 193 | +0.052 | [-0.105, +0.209] | 0.65 | 0.258 | -1.43% |
| B (B@D) | 3 | 135 | +0.030 | [-0.156, +0.216] | 0.32 | 0.377 | -0.04% |
| C (A@E) | 1 | 266 | +0.147 | [-0.077, +0.370] | 1.29 | 0.099 | -19.70% |
| C (A@E) | 2 | 182 | +0.154 | [-0.107, +0.415] | 1.16 | 0.123 | -11.91% |
| C (A@E) | 3 | 122 | +0.148 | [-0.165, +0.460] | 0.94 | 0.176 | -7.85% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (198/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (193/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (182/500)** · SD observada 1.79 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.014, t = 0.77
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.005, t = -0.25

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 43277 en 411 partidos · cambios de lesiones registrados: 2798

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._