# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **299** · ventana E (24 h) **300**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 340 · capturados **299 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 340 · capturados **300 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 215 | -0.009 | [-0.153, +0.135] | -0.13 | 0.551 | -7.79% |
| A (A@D) | 2 | 156 | -0.019 | [-0.199, +0.161] | -0.21 | 0.583 | -6.00% |
| A (A@D) | 3 | 100 | -0.150 | [-0.342, +0.042] | -1.55 | 0.938 | -10.73% |
| B (B@D) | 1 | 229 | -0.026 | [-0.167, +0.114] | -0.37 | 0.643 | -6.94% |
| B (B@D) | 2 | 159 | -0.031 | [-0.187, +0.124] | -0.40 | 0.655 | -3.11% |
| B (B@D) | 3 | 108 | -0.083 | [-0.249, +0.082] | -1.00 | 0.840 | -1.50% |
| C (A@E) | 1 | 221 | +0.190 | [-0.059, +0.439] | 1.50 | 0.067 | -23.17% |
| C (A@E) | 2 | 150 | +0.180 | [-0.116, +0.476] | 1.20 | 0.116 | -12.24% |
| C (A@E) | 3 | 98 | +0.133 | [-0.223, +0.488] | 0.74 | 0.230 | -6.61% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (156/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (159/500)** · SD observada 0.99 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (150/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.016, t = -0.81
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.06

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 35218 en 342 partidos · cambios de lesiones registrados: 2376

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._