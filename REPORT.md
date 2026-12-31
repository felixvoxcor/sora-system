# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **451** · ventana E (24 h) **435**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 492 · capturados **451 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 492 · capturados **435 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 339 | +0.012 | [-0.111, +0.135] | 0.19 | 0.425 | -4.89% |
| A (A@D) | 2 | 250 | +0.032 | [-0.119, +0.183] | 0.42 | 0.338 | -2.40% |
| A (A@D) | 3 | 158 | -0.006 | [-0.194, +0.182] | -0.07 | 0.526 | -8.46% |
| B (B@D) | 1 | 351 | +0.080 | [-0.046, +0.205] | 1.25 | 0.106 | -5.64% |
| B (B@D) | 2 | 247 | +0.057 | [-0.088, +0.201] | 0.77 | 0.220 | -4.49% |
| B (B@D) | 3 | 175 | +0.000 | [-0.169, +0.169] | 0.00 | 0.500 | -3.25% |
| C (A@E) | 1 | 328 | +0.043 | [-0.170, +0.255] | 0.40 | 0.346 | -12.84% |
| C (A@E) | 2 | 222 | +0.086 | [-0.164, +0.336] | 0.67 | 0.250 | -7.26% |
| C (A@E) | 3 | 151 | +0.086 | [-0.219, +0.391] | 0.56 | 0.289 | -5.41% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (250/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (247/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (222/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.90
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.000, t = 0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 55295 en 505 partidos · cambios de lesiones registrados: 3520

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._