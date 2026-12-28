# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **437** · ventana E (24 h) **421**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 478 · capturados **437 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 478 · capturados **421 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 328 | +0.015 | [-0.110, +0.140] | 0.24 | 0.405 | -5.19% |
| A (A@D) | 2 | 244 | +0.033 | [-0.120, +0.185] | 0.42 | 0.336 | -3.11% |
| A (A@D) | 3 | 154 | +0.006 | [-0.184, +0.197] | 0.07 | 0.473 | -8.54% |
| B (B@D) | 1 | 339 | +0.094 | [-0.033, +0.222] | 1.45 | 0.073 | -5.10% |
| B (B@D) | 2 | 238 | +0.076 | [-0.071, +0.222] | 1.02 | 0.155 | -3.26% |
| B (B@D) | 3 | 168 | +0.024 | [-0.149, +0.197] | 0.27 | 0.393 | -1.49% |
| C (A@E) | 1 | 319 | +0.034 | [-0.182, +0.251] | 0.31 | 0.377 | -13.35% |
| C (A@E) | 2 | 216 | +0.074 | [-0.180, +0.328] | 0.57 | 0.283 | -7.31% |
| C (A@E) | 3 | 145 | +0.069 | [-0.243, +0.381] | 0.44 | 0.332 | -5.41% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (244/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (238/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (216/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.93
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.22

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 53085 en 482 partidos · cambios de lesiones registrados: 3389

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._