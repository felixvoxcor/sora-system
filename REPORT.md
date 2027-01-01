# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **464** · ventana E (24 h) **444**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 505 · capturados **464 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 505 · capturados **444 (88%)** · sin cuotas 54 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 349 | +0.009 | [-0.112, +0.129] | 0.14 | 0.444 | -5.96% |
| A (A@D) | 2 | 258 | +0.031 | [-0.116, +0.178] | 0.42 | 0.339 | -3.18% |
| A (A@D) | 3 | 165 | -0.012 | [-0.193, +0.169] | -0.13 | 0.552 | -8.84% |
| B (B@D) | 1 | 359 | +0.081 | [-0.042, +0.204] | 1.29 | 0.099 | -6.17% |
| B (B@D) | 2 | 253 | +0.051 | [-0.090, +0.193] | 0.71 | 0.238 | -5.25% |
| B (B@D) | 3 | 179 | -0.006 | [-0.171, +0.160] | -0.07 | 0.526 | -3.29% |
| C (A@E) | 1 | 337 | +0.045 | [-0.163, +0.252] | 0.42 | 0.337 | -12.91% |
| C (A@E) | 2 | 228 | +0.083 | [-0.161, +0.328] | 0.67 | 0.251 | -7.22% |
| C (A@E) | 3 | 155 | +0.084 | [-0.214, +0.382] | 0.56 | 0.290 | -5.42% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (258/500)** · SD observada 1.20 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (253/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (228/500)** · SD observada 1.87 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.94
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 56279 en 512 partidos · cambios de lesiones registrados: 3587

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._