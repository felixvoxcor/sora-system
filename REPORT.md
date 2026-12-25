# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **412** · ventana E (24 h) **399**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 453 · capturados **412 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 453 · capturados **399 (88%)** · sin cuotas 47 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 308 | +0.003 | [-0.127, +0.134] | 0.05 | 0.481 | -7.00% |
| A (A@D) | 2 | 228 | +0.031 | [-0.130, +0.191] | 0.38 | 0.353 | -4.60% |
| A (A@D) | 3 | 143 | +0.000 | [-0.200, +0.200] | 0.00 | 0.500 | -9.45% |
| B (B@D) | 1 | 321 | +0.081 | [-0.051, +0.213] | 1.21 | 0.113 | -6.23% |
| B (B@D) | 2 | 226 | +0.058 | [-0.092, +0.207] | 0.76 | 0.224 | -3.97% |
| B (B@D) | 3 | 159 | +0.019 | [-0.160, +0.197] | 0.21 | 0.417 | -0.69% |
| C (A@E) | 1 | 303 | +0.089 | [-0.127, +0.306] | 0.81 | 0.209 | -15.05% |
| C (A@E) | 2 | 205 | +0.122 | [-0.140, +0.384] | 0.92 | 0.180 | -6.99% |
| C (A@E) | 3 | 136 | +0.147 | [-0.175, +0.469] | 0.90 | 0.184 | -4.80% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (228/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (226/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (205/500)** · SD observada 1.90 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.018, t = 1.03
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.13

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 50323 en 458 partidos · cambios de lesiones registrados: 3213

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._