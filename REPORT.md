# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **328** · ventana E (24 h) **327**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 369 · capturados **328 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 369 · capturados **327 (89%)** · sin cuotas 35 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 238 | +0.025 | [-0.112, +0.162] | 0.36 | 0.359 | -9.52% |
| A (A@D) | 2 | 177 | +0.028 | [-0.141, +0.197] | 0.33 | 0.371 | -7.49% |
| A (A@D) | 3 | 114 | -0.079 | [-0.270, +0.112] | -0.82 | 0.792 | -15.03% |
| B (B@D) | 1 | 250 | -0.008 | [-0.140, +0.124] | -0.12 | 0.547 | -9.41% |
| B (B@D) | 2 | 173 | -0.017 | [-0.162, +0.127] | -0.24 | 0.594 | -6.61% |
| B (B@D) | 3 | 120 | -0.058 | [-0.211, +0.094] | -0.76 | 0.775 | -6.63% |
| C (A@E) | 1 | 243 | +0.177 | [-0.052, +0.406] | 1.52 | 0.065 | -23.04% |
| C (A@E) | 2 | 166 | +0.181 | [-0.091, +0.452] | 1.31 | 0.095 | -14.88% |
| C (A@E) | 3 | 109 | +0.156 | [-0.168, +0.480] | 0.95 | 0.171 | -12.54% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (177/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (173/500)** · SD observada 0.96 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (166/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.000, t = 0.01
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.012, t = -0.67

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 39273 en 373 partidos · cambios de lesiones registrados: 2542

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._