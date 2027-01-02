# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **470** · ventana E (24 h) **449**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 511 · capturados **470 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 511 · capturados **449 (88%)** · sin cuotas 55 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 354 | +0.008 | [-0.110, +0.127] | 0.14 | 0.444 | -6.22% |
| A (A@D) | 2 | 263 | +0.030 | [-0.114, +0.175] | 0.42 | 0.339 | -3.59% |
| A (A@D) | 3 | 167 | -0.012 | [-0.191, +0.167] | -0.13 | 0.552 | -8.80% |
| B (B@D) | 1 | 364 | +0.080 | [-0.042, +0.201] | 1.29 | 0.099 | -5.89% |
| B (B@D) | 2 | 257 | +0.051 | [-0.089, +0.190] | 0.71 | 0.238 | -4.49% |
| B (B@D) | 3 | 183 | -0.005 | [-0.168, +0.157] | -0.07 | 0.526 | -2.27% |
| C (A@E) | 1 | 341 | +0.059 | [-0.147, +0.264] | 0.56 | 0.288 | -12.81% |
| C (A@E) | 2 | 232 | +0.103 | [-0.138, +0.345] | 0.84 | 0.200 | -7.17% |
| C (A@E) | 3 | 159 | +0.113 | [-0.180, +0.406] | 0.76 | 0.223 | -5.40% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (263/500)** · SD observada 1.19 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (257/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (232/500)** · SD observada 1.87 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.014, t = 0.92
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 57092 en 519 partidos · cambios de lesiones registrados: 3640

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._