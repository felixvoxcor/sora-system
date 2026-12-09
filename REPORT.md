# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **300** · ventana E (24 h) **301**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 341 · capturados **300 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 341 · capturados **301 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 216 | -0.009 | [-0.153, +0.134] | -0.13 | 0.551 | -8.22% |
| A (A@D) | 2 | 157 | -0.019 | [-0.198, +0.160] | -0.21 | 0.583 | -6.60% |
| A (A@D) | 3 | 101 | -0.149 | [-0.339, +0.042] | -1.55 | 0.938 | -11.62% |
| B (B@D) | 1 | 230 | -0.026 | [-0.166, +0.114] | -0.37 | 0.643 | -7.34% |
| B (B@D) | 2 | 159 | -0.031 | [-0.187, +0.124] | -0.40 | 0.655 | -3.11% |
| B (B@D) | 3 | 108 | -0.083 | [-0.249, +0.082] | -1.00 | 0.840 | -1.50% |
| C (A@E) | 1 | 222 | +0.180 | [-0.068, +0.429] | 1.43 | 0.077 | -23.52% |
| C (A@E) | 2 | 151 | +0.166 | [-0.130, +0.461] | 1.11 | 0.135 | -12.82% |
| C (A@E) | 3 | 98 | +0.133 | [-0.223, +0.488] | 0.74 | 0.230 | -6.61% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (157/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (159/500)** · SD observada 0.99 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (151/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.016, t = -0.81
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.05

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 35309 en 342 partidos · cambios de lesiones registrados: 2383

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._