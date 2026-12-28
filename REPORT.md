# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **431** · ventana E (24 h) **415**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 472 · capturados **431 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 472 · capturados **415 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 323 | +0.012 | [-0.113, +0.138] | 0.19 | 0.423 | -5.47% |
| A (A@D) | 2 | 240 | +0.033 | [-0.120, +0.187] | 0.43 | 0.334 | -3.85% |
| A (A@D) | 3 | 151 | +0.007 | [-0.184, +0.197] | 0.07 | 0.473 | -9.23% |
| B (B@D) | 1 | 334 | +0.087 | [-0.041, +0.214] | 1.34 | 0.090 | -5.37% |
| B (B@D) | 2 | 234 | +0.064 | [-0.081, +0.209] | 0.87 | 0.193 | -4.01% |
| B (B@D) | 3 | 165 | +0.024 | [-0.149, +0.197] | 0.28 | 0.391 | -1.99% |
| C (A@E) | 1 | 317 | +0.057 | [-0.159, +0.272] | 0.52 | 0.302 | -13.41% |
| C (A@E) | 2 | 214 | +0.107 | [-0.144, +0.359] | 0.84 | 0.201 | -7.33% |
| C (A@E) | 3 | 143 | +0.119 | [-0.190, +0.428] | 0.76 | 0.224 | -5.42% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (240/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (234/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (214/500)** · SD observada 1.87 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.018, t = 1.09
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.10

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 52784 en 478 partidos · cambios de lesiones registrados: 3356

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._