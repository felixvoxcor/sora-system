# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **383** · ventana E (24 h) **374**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 424 · capturados **383 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 424 · capturados **374 (88%)** · sin cuotas 43 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 284 | -0.007 | [-0.145, +0.131] | -0.10 | 0.540 | -6.58% |
| A (A@D) | 2 | 211 | +0.033 | [-0.135, +0.201] | 0.39 | 0.349 | -5.09% |
| A (A@D) | 3 | 133 | -0.015 | [-0.224, +0.194] | -0.14 | 0.556 | -11.29% |
| B (B@D) | 1 | 296 | +0.064 | [-0.074, +0.202] | 0.91 | 0.180 | -6.08% |
| B (B@D) | 2 | 207 | +0.063 | [-0.098, +0.224] | 0.77 | 0.221 | -3.51% |
| B (B@D) | 3 | 146 | +0.021 | [-0.171, +0.212] | 0.21 | 0.416 | -1.06% |
| C (A@E) | 1 | 283 | +0.092 | [-0.128, +0.311] | 0.82 | 0.205 | -17.76% |
| C (A@E) | 2 | 191 | +0.084 | [-0.180, +0.347] | 0.63 | 0.266 | -10.04% |
| C (A@E) | 3 | 128 | +0.109 | [-0.205, +0.424] | 0.69 | 0.246 | -6.18% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (211/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (207/500)** · SD observada 1.17 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo C (A@E): **EN CURSO (191/500)** · SD observada 1.85 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.018, t = 0.98
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.06

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 46264 en 434 partidos · cambios de lesiones registrados: 2985

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._