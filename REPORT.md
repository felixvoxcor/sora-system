# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **295** · ventana E (24 h) **296**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 336 · capturados **295 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 336 · capturados **296 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 212 | +0.005 | [-0.141, +0.150] | 0.06 | 0.475 | -7.41% |
| A (A@D) | 2 | 153 | +0.000 | [-0.182, +0.182] | 0.00 | 0.500 | -5.43% |
| A (A@D) | 3 | 97 | -0.124 | [-0.319, +0.072] | -1.25 | 0.894 | -9.98% |
| B (B@D) | 1 | 225 | -0.018 | [-0.160, +0.124] | -0.25 | 0.597 | -6.99% |
| B (B@D) | 2 | 156 | -0.026 | [-0.182, +0.131] | -0.32 | 0.627 | -3.72% |
| B (B@D) | 3 | 105 | -0.076 | [-0.243, +0.091] | -0.91 | 0.816 | -2.34% |
| C (A@E) | 1 | 218 | +0.211 | [-0.040, +0.462] | 1.66 | 0.049 | -22.97% |
| C (A@E) | 2 | 147 | +0.211 | [-0.088, +0.510] | 1.39 | 0.083 | -11.72% |
| C (A@E) | 3 | 96 | +0.156 | [-0.204, +0.517] | 0.86 | 0.196 | -6.62% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (153/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (156/500)** · SD observada 0.99 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (147/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.013, t = -0.66
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 34616 en 340 partidos · cambios de lesiones registrados: 2351

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._