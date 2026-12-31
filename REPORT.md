# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **457** · ventana E (24 h) **440**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 498 · capturados **457 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 498 · capturados **440 (88%)** · sin cuotas 51 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 344 | +0.015 | [-0.107, +0.136] | 0.24 | 0.407 | -5.72% |
| A (A@D) | 2 | 254 | +0.035 | [-0.113, +0.184] | 0.47 | 0.320 | -3.19% |
| A (A@D) | 3 | 161 | -0.006 | [-0.191, +0.178] | -0.07 | 0.526 | -8.99% |
| B (B@D) | 1 | 354 | +0.076 | [-0.048, +0.201] | 1.20 | 0.115 | -5.90% |
| B (B@D) | 2 | 250 | +0.052 | [-0.091, +0.195] | 0.72 | 0.237 | -4.87% |
| B (B@D) | 3 | 177 | -0.006 | [-0.173, +0.161] | -0.07 | 0.527 | -3.27% |
| C (A@E) | 1 | 333 | +0.045 | [-0.164, +0.255] | 0.42 | 0.336 | -13.00% |
| C (A@E) | 2 | 225 | +0.080 | [-0.167, +0.327] | 0.64 | 0.262 | -7.66% |
| C (A@E) | 3 | 152 | +0.079 | [-0.224, +0.382] | 0.51 | 0.304 | -6.03% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (254/500)** · SD observada 1.20 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (250/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (225/500)** · SD observada 1.88 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.95
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.04

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 56117 en 506 partidos · cambios de lesiones registrados: 3558

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._